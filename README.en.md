# Business Research Proposal

[中文](README.md) · [Skill instructions](SKILL.md) · [Changelog](CHANGELOG.md)

A Chinese-first Agent Skill for research proposals in business administration, marketing, consumer behavior, and related fields. It helps early-stage researchers narrow a question, verify literature, build a theoretical framework, select a feasible method, revise academic Chinese, and respond to peer review.

## Use

Place the complete `business-research-proposal` folder in your client’s skill discovery path and retain its name and layout. Consult your client for the exact location and invocation syntax. In environments without discovery, supply [SKILL.md](SKILL.md) together with the relevant reference and template files.

> Use business-research-proposal to review my marketing proposal. I can recruit online participants over six weeks and have no access to sales records. Help me narrow the question, identify literature to verify, and propose a feasible design.

| Path | Contents |
| --- | --- |
| [references/](references/) | Research questions, theory, evidence, methods, Chinese writing, and peer review |
| [assets/](assets/) | Proposal template and evidence matrix |
| [examples/](examples/) | Fictional experiment and qualitative case |
| [evals/](evals/) | Seven evaluation cases, assertions, and rerun instructions |

The package follows the [Agent Skills specification](https://agentskills.io/specification). Static checks cover layout, metadata, relative links, and eval structure. Skill-versus-baseline, cross-model, and client compatibility runs are pending. Researchers should confirm all proposed assumptions, methods, and sampling plans against their actual constraints.

Original repository materials use the [MIT license](LICENSE). See [sources and licensing](SOURCES.md) for external links and attribution.
