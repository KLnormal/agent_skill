# 个人代码风格的统一示例

四个例子展示如何划分职责、保留必要状态，并把检查放在掌握约束的位置。示例使用 C++17 和 C99。仿写时沿用目标工程的语言版本、参数和控制律。

## 先明确本模块负责的边界

| 模块 | 本模块负责 | 由其他模块提供的保证 |
| --- | --- | --- |
| 比例张力控制器 | 根据张力误差计算请求力矩 | 有效反馈和目标。执行器输出范围由输出封装约束 |
| 执行器输出封装 | 本执行器的命令限幅、单位转换和发送 | 上层提供有效命令。通信状态及系统停机由对应模块负责 |
| 轨迹限速器 | 约束本次目标变化量 | 配置入口保证合法速度。调用者提供正的 dt |

这是分工示例，不要求为每列创建一个新模块，也不要求增加表中未涉及需求的保护功能。

## 示例一　控制器只计算请求力矩

左右通道均采用比例张力控制，输入单位 N，输出单位 N·m，kp 的单位为 N·m/N。输出封装已经负责执行器的力矩上限，因此控制器不重复限幅。

`app_tension_controller.h`

```cpp
#ifndef APP_TENSION_CONTROLLER_H
#define APP_TENSION_CONTROLLER_H

namespace Tension {

typedef struct {
    float left_force, right_force;
} tension_state;

typedef struct {
    float left_tor, right_tor;
} tension_output;

class tension_controller {
public:
    explicit tension_controller(float kp):kp_(kp) {}
    tension_output process(tension_state current, tension_state target) const;

private:
    float kp_;
};

} // namespace Tension

#endif // APP_TENSION_CONTROLLER_H
```

`app_tension_controller.cpp`

```cpp
#include "app_tension_controller.h"

Tension::tension_output Tension::tension_controller::process(
    tension_state current, tension_state target) const {
    float delta_left  = target.left_force - current.left_force;
    float delta_right = target.right_force - current.right_force;
    return {kp_ * delta_left, kp_ * delta_right};
}
```

本模块无跨周期计算历史，直接返回结果即可。无需缓存输入、目标和输出，也无需 `update/tick/get/clear` 套装。若需求改为 PI 控制，再增加积分状态及必要的积分约束。

## 示例二　输出模块承担力矩限幅

下面的纯函数表示执行器输出封装内部的限幅计算。该模块随后按已有驱动接口发送结果。

```cpp
#include <algorithm>

namespace Actuator {

// 配置入口保证 max_tor >= 0，调用方提供有限力矩值。单位 N·m。
float tor_limit(float tor, float max_tor) {
    return std::clamp(tor, -max_tor, max_tor);
}

} // namespace Actuator
```

这个工作单位只负责将力矩约束在有效幅值内。协议检查、设备在线状态、急停、故障锁存和恢复流程属于其他职责，不嵌入这个函数。不要在每个上游控制器中再次施加同一执行器幅值限制。

若某个限幅是算法自身的一部分，例如积分状态约束，它仍属于算法模块。其物理含义与最终执行器命令限幅不同，不应作为“重复保护”删除。

## 示例三　由契约保证调用条件

轨迹限速器保存当前位置。调用者保证目标有效且 dt > 0，配置入口保证 max_speed >= 0。接口用一句注释表达前提，周期计算不再逐项检查。

在头文件中声明限速器。

```cpp
namespace PathReference {

class slope_limit {
public:
    explicit slope_limit(float max_speed):max_speed_(max_speed) {}
    float process(float target, float dt); // target 单位 m，dt 单位 s，且 dt > 0
    void target_set(float current);

private:
    float max_speed_;
    float current_ = 0.0f;
};

} // namespace PathReference
```

源文件包含声明头文件及 `<algorithm>`。

```cpp
float PathReference::slope_limit::process(float target, float dt) {
    float delta_limit = max_speed_ * dt;
    current_ += std::clamp(target - current_, -delta_limit, delta_limit);
    return current_;
}

void PathReference::slope_limit::target_set(float current) {
    current_ = current;
}
```

`delta_limit` 表达本周期允许的位置变化量，值得保留。无需为 `target - current_` 再建立一次性转存，也无需增加初始化标志、错误码或回退状态。

## 示例四　同一习惯在 C 中的表达

本例是新编写的 C99 示例。自定义帧为 `[id, raw高字节, raw低字节, sum]`，`sum` 是前 3 字节之和的低 8 位。职责是解析一帧、更新反馈并通知。不包含发送、在线监测、重试和设备控制。

`sample_device.h`

```c
#ifndef SAMPLE_DEVICE_H
#define SAMPLE_DEVICE_H
#include <stdint.h>

typedef struct Sample_Device Sample_Device;
typedef void (*Sample_Callback)(Sample_Device *device);

struct Sample_Device {
    uint8_t id;
    uint16_t raw;
    Sample_Callback callback;
};

/* 对象及输入缓冲区有效，frame可读count字节。调用方串行调用。
 * 回调可选，在raw更新后同步调用。返回 0 表示接收成功，-1 表示帧不匹配。 */
void Sample_Init(Sample_Device *device, uint8_t id);
void Sample_Subscribe(Sample_Device *device, Sample_Callback callback);
int Sample_Receive(Sample_Device *device, const uint8_t *frame, uint8_t count);

#endif
```

`sample_device.c`

```c
#include "sample_device.h"

void Sample_Init(Sample_Device *device, uint8_t id) {
    *device = (Sample_Device){.id = id};
}

void Sample_Subscribe(Sample_Device *device, Sample_Callback callback) {
    device->callback = callback;
}

int Sample_Receive(Sample_Device *device, const uint8_t *frame, uint8_t count) {
    if(count != 4) { return -1; }
    if(frame[0] != device->id) { return -1; }
    uint8_t sum = (uint8_t)(frame[0] + frame[1] + frame[2]);
    if(sum != frame[3]) { return -1; }

    device->raw = (uint16_t)(((uint16_t)frame[1] << 8) | frame[2]);
    if(device->callback) { device->callback(device); }
    return 0;
}
```

这里的帧长、ID 和校验检查属于接收职责，应该保留。额外的对象注册表、空指针检查链、初始化标志、重试队列和故障恢复不属于题设。调用者直接读 `device.raw` 即可，不再另加同义 getter。示例按串行调用契约实现，不承诺跨线程原子读取。

## 应避免的扩张

- 给上面的力矩限幅函数加在线判断、急停条件、自动重连或故障状态机。
- 给输入契约已成立的算法逐层添加空指针、NaN、参数范围和初始化检查。
- 给比例控制器缓存输入和输出，再增加三个转发接口。
- 把每个算式拆成一个类，或为没有独立操作语义的赋值增加包装函数。隐藏协议编码的短 API 可以保留。
- 为压缩行数使用嵌套三目与带副作用表达式，或删除与实际功能相关的检查。

## 仿写验证请求

| 请求 | 预期生成结果 |
| --- | --- |
| 已有输出模块限幅，新增双通道 P 控制器 | 直接计算请求值并返回，不再重复设备限幅 |
| 实现力矩输出封装，只要求幅值约束与发送 | 限幅和驱动调用，不附带故障恢复框架 |
| 已知有效 dt，新增目标斜率限制 | 必要的历史状态和单步计算，不重复检查周期 |
| 新增 PI 控制并明确要求抗积分饱和 | 实现所要求的积分约束，不因追求简短省略控制功能 |
| 编写无状态单位换算 | 一个简洁函数，无生命周期套装 |

这些是验收预期，不表示已经完成独立 AI 的实测。
