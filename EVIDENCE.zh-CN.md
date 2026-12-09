# 企业场景调研与设计依据

这份记录供维护者查阅。工作流按任务读取，不要求 Agent 在执行中查阅本文。调研覆盖用户提供的邮件返工案例、多指令和多轮对话基准、企业现场研究，以及各岗位已有的专业验收实践。

| 场景 | 证据及适用范围 | 转成 Skill 的规则 |
| --- | --- | --- |
| 多条反馈与多轮修订 | IFScale 在合成报告任务上观察到随指令密度增加而出现的漏项和顺序偏差。Laban 等在六类模拟生成任务中观察到多轮可靠性下降和早期错误延续。用户访谈提供了邮件工作流的具体案例。这些材料不足以定出通用的十条阈值。 | 一次收齐反馈，逐项绑定目标和验收证据。按依赖和验证成本拆批。回归时对照可信版本做局部修复。 [IFScale](https://arxiv.org/abs/2507.11538) · [多轮对话研究](https://arxiv.org/abs/2505.06120) |
| 邮件与办公交付 | GDPval 将格式和布局纳入专业交付物的质量判断。Gmail 的官方文档列出了支持的邮件 CSS。邮件标题的字体、行距和字重问题来自用户反馈。截图提供渲染参考，底层样式和其他客户端的实际效果需用可编辑稿和预览验证。 | 先定位邮件主题、预览摘要或正文标题。局部替换后回读源文件，并按目标客户端条件对照预览。 [GDPval](https://openai.com/index/gdpval/) · [Gmail 邮件 CSS](https://developers.google.com/workspace/gmail/design/css) |
| 软件开发 | METR 早期随机实验的对象是熟悉成熟开源仓库的开发者，使用当时的工具在这些任务上耗时增加。后续研究受到参与选择和耗时测量问题影响，难以确定更新工具下的效果。 | 把仓库隐含约束和既有调用方带入检查。衡量从收到反馈到验收的时间，包括人工审查与返工。 [METR 早期实验](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) · [METR 后续说明](https://metr.org/blog/2026-02-24-uplift-update/) |
| 产品与跨职能交付 | HBS 与 BCG 的现场研究发现，AI 辅助的效果随任务变化。P&G 的产品创新实验观察到技术和商业视角的协作收益。两者研究的是特定工作任务，无法覆盖完整产品交付。 | 保留用户证据、负责人、待决问题与可验证的验收条件。区分已评审的方案、上线验收和后续业务结果。 [HBS／BCG 现场研究](https://aiinstitute.hbs.edu/navigating-the-jagged-technological-frontier/) · [P&G 产品创新实验](https://www.nber.org/system/files/working_papers/w33641/w33641.pdf) |
| 企业研发 | PaperBench 对论文复现分项评分，考虑代码实现、执行和结果。基准覆盖选定的 AI 论文。 | 对照版本、日志和产物确认复现范围。工业研发项目需要单独核对原型和生产交付。 [PaperBench](https://openai.com/index/paperbench/) |
| 测试 | Meta 的 TestGen-LLM 案例发现，生成的测试在可构建、稳定通过和增加覆盖三个方面表现不同，团队使用自动过滤识别可用增量。 | 增加测试前先明确预期行为和独立判据。关键回归尽量检查测试能否识别修复前的错误。 [Meta TestGen-LLM](https://arxiv.org/abs/2402.09171) |
| 数据与 BI | Spider 2.0 用企业 SQL 工作流评估模型，涉及多个数据库系统、SQL 方言和多步数据处理。 | 用可信源核准粒度、连接与聚合语义，增加代表性对账和边界检查。 [Spider 2.0](https://arxiv.org/abs/2411.07763) |
| 搜索、广告、推荐 | Microsoft 披露在线实验的样本比例异常及指标解释陷阱。Google 记录线上与训练特征偏差及反馈回路问题。ICLR 论文用 Meta 广告市场实验证明预算约束下干扰值得检查。这些来源提供业务验收依据，未评估 Agent 在这些岗位的具体故障率。 | 在检视 Agent 给出的实验结论时，分别判断离线效果、实验有效性和上线条件。查看相关切片、数据质量、广告预算干扰和护栏指标。 [Microsoft 在线实验](https://www.microsoft.com/en-us/research/articles/patterns-of-trustworthy-experimentation-post-experiment-stage/) · [Google Rules of ML](https://developers.google.com/machine-learning/guides/rules-of-ml) · [广告实验干扰](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b6ffbbacbe2e56f2ec9a0da907382b4a-Abstract-Conference.html) |
| 运营与客服 | 一家企业的客服研究发现收益因员工经验和工作任务而异，并观察到高技能员工对话质量的小幅下降。应用对象是对话助手。 | 从当前政策核对答案和承诺，在代表性例外上演练，并核对转交及升级路径。 [Generative AI at Work](https://doi.org/10.1093/qje/qjae044) |

岗位验收规则是由这些材料推导出的设计选择。团队可以用同类任务比较首次验收通过率、最终漏项、已通过事项回归和到达可接受版本的总耗时，判断规则在自己的工作流中是否减少返工。
