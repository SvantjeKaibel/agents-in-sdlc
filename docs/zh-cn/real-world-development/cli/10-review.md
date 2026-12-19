---
title: "课程 10 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义功能和其他资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在连续的 Tailspin Toys工作流中使用了 GitHub Copilot CLI。你：

- 准备了 Codespace，安装 Copilot CLI，探索项目，并找到了已初始化的筛选议题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并第一个拉取请求（PR）。
- 从筛选议题出发，在 Plan模式中定义方法，在 Autopilot模式中构建功能，并在 Interactive模式中审查结果。
- 使用自定义指令引导智能体，自定义现有的 `quality-checks`技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright模型上下文协议（MCP）服务器，并用它在真实浏览器中探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整的筛选更改，并为筛选 PR授权 Agent Merge。
- 探索用于上下文、模型、分享和可选云委派的斜杠命令。

## 交付成果

本工作坊包含两个 PR里程碑，每个里程碑都位于更新后的 `main`分支创建的新分支上：

1. **星级评分：**在游戏卡片上显示现有的 `starRating`及明确的未评分状态。
2. **筛选和质量工作流：**实现筛选、更新指令并应用于功能、自定义 `quality-checks`报告、创建 QA配置，并包含相关测试。

从规划筛选到创建 PR，始终使用同一个对话和分支。为了简化工作坊流程，我们将这些工作合并到一个 PR中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、自行浏览器检查，以及 Copilot通过 MCP进行的浏览器探索。`quality-checks`技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA会将这些结果与需求和测试覆盖率审查合并，形成最终 PR前的评估。

新增测试应弥补真实缺口；无需新增测试且可通过的 QA运行同样可能是正确的。授权合并前应审查代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

提供给 Copilot的上下文和工具会塑造其工作。在本工作坊中，你更新了指令、自定义了技能、创建了 QA配置并配置了 MCP服务器。可在不同对话中复用这些自定义内容，并根据团队需求调整。指令用于设定标准，技能用于描述可重复任务，自定义智能体用于定义专家角色，MCP服务器用于连接外部工具。应审查实际更改和工具结果，而不仅仅是智能体摘要。

让**模式和模型**匹配任务。使用 **Plan**在构建前思考方法，使用 **Interactive**在聚焦更改时保持参与，使用 **Autopilot**处理范围明确的任务。日常编辑可选择更快的模型，复杂工作可选择能力更强的模型。

上下文的重要性仍不亚于基础设施。清晰说明希望构建的内容、原因和方式，会显著改变结果。

## 继续探索

你已掌握核心工作流。以下是值得了解的更多 CLI功能：

- `/review`：请代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种观点。
- `/fleet`：并行编排独立子任务。
- `/worktree`：为单独任务隔离工作树。
- `/delegate`：将任务发送给 Copilot云智能体。

## 下一步

熟悉任何工具的最好方式，就是持续使用！可用于生产代码、兴趣项目、甚至是思考多年的小应用。与团队分享你的学习成果，也向他们学习。并且，一如既往地探索文档。

如果希望从终端扩展 Tailspin Toys，可继续学习可选的 [Foundry Backer Concierge 系列][foundry]。要比较其他环境，可探索 [VS Code工作坊][vscode]、[GitHub Copilot app工作坊][app]或[Copilot 云智能体工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
