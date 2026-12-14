# 商科研究设计与开题报告

[English](README.en.md) · [Skill 指令](SKILL.md) · [版本记录](CHANGELOG.md)

面向工商管理、市场营销、消费者行为及相关商科的 Agent Skill。适合本科生、研究生及初阶研究者，用于收束选题、查证文献、构建理论模型、选择研究方法、改写中文论证和模拟同行审查。

## 使用

将整个 `business-research-proposal` 目录放入客户端的 Skill 发现路径，并保留目录名和相对路径。具体位置和调用方法以客户端文档为准。在支持按名称调用的客户端选择 `business-research-proposal`。在其他环境可提供 [SKILL.md](SKILL.md) 及任务所需的对应资源。

> 请用 business-research-proposal 审查我的营销开题思路。我只有六周，能招募线上参与者，无法取得实际销售数据。请先缩小研究问题，再列出需查证的文献和可行的研究方案。

| 路径 | 内容 |
| --- | --- |
| [references/](references/) | 选题与模型、文献证据、研究方法、中文写作、同行审查 |
| [assets/](assets/) | 开题报告模板、文献证据矩阵 |
| [examples/](examples/) | 虚构的营销实验与管理案例 |
| [evals/](evals/) | 七个带评分断言的用例及复跑说明 |

内容采用 [Agent Skills 规范](https://agentskills.io/specification)。已核查目录、元数据、相对链接和用例结构。尚未运行有无 Skill 的模型对照、跨模型评测或客户端兼容性测试。假设、方法与样本方案由研究者结合真实条件确认。

原创仓库内容采用 [MIT 许可证](LICENSE)。外部链接及原创内容范围见[来源与许可说明](SOURCES.md)。
