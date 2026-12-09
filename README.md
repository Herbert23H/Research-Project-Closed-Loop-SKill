# Project Closed-Loop Manager SKill for Research Agent 

![Project Closed-Loop Manager：从初稿、批注和修订到可验收交付](./assets/closed-loop-poster.jpg)

面向 Codex 等支持 `SKILL.md` 的 Agent 的科研项目管理 Skill。它帮助长期项目追踪需求、架构边界、实验与证据，并在跨会话交接时恢复工作状态。

同一个安装包也支持企业项目管理，适用于产品、工程、数据分析、运营和跨团队交付。科研、企业和混合模式按项目选择。

## 使用

将 `research-agent-project/` 目录复制到支持技能发现的环境中。例如 Codex 用户级技能目录 `~/.codex/skills/`，然后按环境的技能加载方式重新发现技能。也可在对话中明确要求使用 `research-agent-project`。

适合多阶段科研、跨会话交接、需求变更和实验结果追踪。独立小问题不需要建立项目文档；已有项目应复用现有记录。Skill 不执行实验、不保证模型正确，也不绕过宿主的授权规则。

示例：“使用 research-agent-project 检查当前实验项目，梳理需求、代码和结果的对应关系，然后继续完成尚未验证的基线。”

### 按项目选择模式

安装一次即可在不同项目中切换。可以在项目现有的 Agent 指令或项目说明中固定默认模式，也可以在对话里直接指定。未指定时，Skill 根据当前交付物判断。

| 模式 | 适用场景 | 调用示例 |
| --- | --- | --- |
| 科研 | 假设、基线复现、实验记录、科研结论核验 | 使用 `$research-agent-project` 的科研模式继续复现基线。 |
| 企业 | 产品需求、跨团队依赖、交付验收、上线观察或运营交接 | 使用 `$research-agent-project` 的企业模式梳理看板需求、依赖和验收。 |
| 混合 | 既要验证研究结论，又要交付业务系统 | 使用 `$research-agent-project` 的混合模式跟踪模型实验结果与上线验收。 |

配置 Codex 项目时，可在项目现有的 `AGENTS.md` 中加一行，例如“使用 `research-agent-project` 管理本项目时，默认采用企业模式。”科研或混合项目可以替换模式名称。用户也可以为当前任务指定其他模式。

单模式只加载对应的流程。混合模式共用项目记录，分别核对科研证据和业务验收。

- [科研流程](research-agent-project/references/research-workflow.md)保留原有项目管理流程与科研证据规范。
- [企业流程](research-agent-project/references/business-workflow.md)补充责任人与依赖、指标口径、需求变更、验收、上线和交接。

### 多轮修订与岗位验收

可以一次提交全部批注。Skill 会记录每条反馈的目标、修改和验收方式，再按依赖和验证成本分批执行。下一轮新增需求时，会保留仍然有效的验收结果，并复查受新修改影响的部分。 [多轮修订流程](research-agent-project/references/iterative-revision.md)

已有邮件或课件需要局部改字时，可以说“使用 `$research-agent-project` 的企业模式，按批注修改这版邮件。以已确认的草稿为基线，保留正文标题的字体、字号、字重和行距，复查移动端预览。” [保格式编辑](research-agent-project/references/format-preserving-edits.md)

企业模式按交付物选择核验指引，覆盖产品、开发、研发、测试、数据、搜索／广告／推荐、市场和运营。科研与混合模式也可按需使用多轮修订流程。 [岗位场景](research-agent-project/references/business-scenarios.md) · [调研与设计依据](EVIDENCE.zh-CN.md)

## 设计来源与边界

灵感来自小红书讨论和评论摘要，重点是持久化需求、模块职责和跨会话交接。不将评论中的固定上下文百分比、模型路由推测或强制每步审批视为事实或通用要求。科研证据和复现记录是针对本 Skill 用途的扩展。参考了本地 `ccf-pipeline-orchestrator` 的证据门槛和连续性思路；本 Skill 可独立使用。

