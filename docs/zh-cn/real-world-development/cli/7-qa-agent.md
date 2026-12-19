---
title: "课程 7 - 创建并使用 QA 智能体"
description: "创建一个 QA自定义智能体，将议题需求、quality-checks技能和 Playwright MCP结合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks`技能运行自动检查，并使用 Playwright MCP在浏览器中观察筛选体验。接下来将这些能力整合到具有明确 QA流程的自定义智能体中。

在本课中，你将：

- 了解自定义智能体如何使用指令、技能和 MCP工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA智能体，并根据筛选议题审查其发现。

## 场景

Tailspin Toys希望在创建拉取请求（PR）前，对需求、代码质量、自动检查、测试覆盖率和浏览器行为进行一致审查。自定义智能体可以协调该 QA流程并提供可复用报告。

## 什么是自定义智能体？

自定义智能体是在 Markdown配置中定义的专用版 Copilot。配置描述智能体的用途、指令和可用工具。本工作坊会在 `.github/agents/qa.agent.md`中定义 QA角色，并在 Copilot CLI中选择它。

你使用过的各种自定义功能承担不同工作：资源库指令描述团队标准，`quality-checks`技能打包可重复的检查，Playwright MCP提供浏览器工具，QA配置说明 Copilot应如何使用这些能力评估需求并报告发现，而不会取代它们，也无需另起会话。

## 创建 QA配置

在创建功能 PR之前，请 Copilot创建可复用的 QA配置。该配置应定义 QA执行的检查及必须遵守的边界。

1. 返回 Codespace，并确认筛选对话处于 Interactive模式。
2. 请默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置

使用新智能体前，审查其配置，确认 Copilot捕获了预期的 QA工作流和边界。这可防止不完整或范围过宽的智能体在只希望验证功能时修改功能。

1. 输入 `/diff`并打开 `.github/agents/qa.agent.md`。
2. 阅读前置元数据。`description`为必需项；`name`为可选项，但包含它可提供清晰的显示名称。
3. 阅读配置指令，确认 QA会从需求出发、遵循资源库指令、运行 `quality-checks`技能并使用 Playwright MCP。
4. 确信 QA会报告支持证据，修改实现代码前会询问，并且不会提交更改或创建拉取请求。
5. 如果生成的配置缺少任何职责或边界，请继续前先让默认智能体修订。

## 针对议题运行 QA

Copilot CLI会在对话开始时加载项目智能体。创建配置后恢复相同的筛选对话，再选择 QA，以便它使用上下文中已有的议题和规划决定。

1. 使用以下提示词启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于刚创建智能体，它可能不会出现在可用智能体列表中，但它确实存在，上述命令会激活它。

2. 使用以下提示词请 QA智能体审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA智能体开始工作！
4. 完成后阅读它提供的报告！

## 总结与后续步骤

你已向工作流添加可复用的专家角色，并审查了其工作。在本课中，你：

- 了解了自定义智能体如何使用指令、技能和 MCP工具。
- 创建并检查了可复用的质量保证配置。
- 选择了 QA智能体，并根据筛选议题审查其发现。

现在，实现、技能更新、QA配置、测试和验证报告都已准备好进行审查。接下来，[将它们整合到功能 PR中并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
