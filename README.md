# 个人 Agent Skills

开发前先读 [个人开发偏好](taste.md)，再按任务选择下方技能。只提供部分文件时，将 `taste.md` 与所选技能一起交给 Agent。

每个分类下的子目录都是一个可独立使用的 skill，入口是其中的 `SKILL.md`。

| 分类 | Skill | 适用场景 |
| --- | --- | --- |
| [coding](coding/) | [author-control-style](coding/author-control-style/SKILL.md) | 编写和修改 C/C++，确定接口、状态、命名、边界检查和计算写法 |
| [project](project/) | [project-organization](project/project-organization/SKILL.md) | 安排文件位置、模块依赖、开发步骤、变更范围与验收方式 |
| [other](other/) | [technical-review](other/technical-review/SKILL.md) | 审查技术方案与故障归因，核对反证，设计最小验证实验 |

## 使用

选择包含 `SKILL.md` 的子目录，连同其中的 `agents/` 和随附参考文件一起交给 AI。只支持文本输入时，先提供 `SKILL.md`，再按其中的相对路径补充所需示例。

按任务可以单独调用，也可以组合使用。

- `$author-control-style` 给现有速度控制器增加目标斜率限制，沿用已有接口。
- `$project-organization` 查看当前目录与构建配置，确定新观测器、参数和测试文件放在哪里。
- `$technical-review` 我认为控制延迟来自滤波器，准备提高截止频率。请结合代码和日志评估。

当一个请求同时包含技术假设和实现要求时，先用 `$technical-review` 检验假设。涉及跨模块改动时用 `$project-organization` 确定影响范围，再用 `$author-control-style` 完成实现。

## 维护

每个 skill 只保留一份主规则。新示例放到对应技能的 `references/`，从入口按需引用。新增技能按主要用途归类。代码写法放在 `coding/`，工程组织与开发流程放在 `project/`，其余通用能力放在 `other/`。
