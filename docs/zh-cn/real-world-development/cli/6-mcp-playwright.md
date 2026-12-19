---
title: "课程 6 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中检查或配置 Playwright MCP，并用它在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

如前所述，编写代码只是工作的一部分。还需要处理数据、外部服务，并允许 Copilot使用更多自动化方式。这正是 MCP服务器的作用。MCP服务器让 Copilot超越 CLI内置功能，为它提供更多工具和服务。

在本课中，你将：

- 了解模型上下文协议（MCP）以及 Copilot CLI如何使用它。
- 如果尚未提供 Playwright MCP服务器，则添加该服务器。
- 请智能体驱动浏览器并探索筛选功能。

## 场景

虽然单元测试和端到端测试很重要，但验证 UI更新需要实际与 UI交互。希望 Copilot能够像用户一样使用正在开发的网站，以进一步自动化更改过程，并增强对更新按预期工作的信心。

## 什么是模型上下文协议（MCP）？

[模型上下文协议（MCP）][mcp-blog-post]为 AI智能体提供与外部工具和服务通信的方式。通过 MCP，AI智能体可以实时与外部工具和服务通信，从而访问最新信息并代你执行操作。

这些工具和资源通过 MCP服务器访问，MCP服务器充当 AI智能体与外部工具和服务之间的桥梁。每个 MCP服务器代表一组 AI智能体可访问的不同工具和资源。

一些常见的 MCP服务器包括：

- **[GitHub MCP服务器][github-mcp]**：提供用于管理 GitHub资源库、议题和拉取请求的 API访问。
- **[Playwright MCP服务器][playwright-mcp-server]**：使用 Playwright提供浏览器自动化功能。

还有许多其他 MCP服务器。GitHub维护[MCP注册表][mcp-registry]，以提升生态系统的可发现性和贡献便利性。

> [!CAUTION]
> 应像对待项目中的其他依赖项一样对待 MCP服务器。使用之前，请审查其源代码、核实发布者，并考虑安全影响。

## 添加 Playwright MCP服务器

如果尚未提供 Playwright MCP服务器，请添加它，以便 Copilot能够像用户一样与网站交互。

> [!NOTE]
> 如果 Copilot CLI中已配置 Playwright MCP，请跳过以下设置步骤并继续下一节。

1. 返回 Codespace。
2. 在 Copilot CLI中输入以下命令，打开添加 MCP服务器对话框：

   ```plaintext
   /mcp add
   ```

3. 名称处输入 `playwright`，然后按 <kbd>Tab</kbd>。
4. 按 <kbd>Enter</kbd>确认服务器类型为 **STDIO**，然后按 <kbd>Tab</kbd>。
5. 在 **Command**对话框中粘贴：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存新的 MCP服务器。
7. 按 <kbd>Esc</kbd>退出 MCP对话框。

## 请 Copilot通过 Playwright探索功能

之前已手动确认功能是否按预期运行。现在使用 Copilot提供的 Playwright MCP服务器执行相同验证！

1. 使用以下提示词，请 Copilot使用 Playwright MCP服务器验证功能：

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 实际上不必明确要求 Copilot使用 MCP服务器，因为它通常会自行判断。但既然已知道应使用的工具，适当提示不会有坏处！这有助于获得更一致的结果，也能节省部分 token。

2. 观察 Copilot列出在浏览器中执行的各项步骤，以确认功能正常。
3. 阅读报告并确所有行为均符合预期。

Copilot会启动服务器、使用 Playwright与网站交互、停止服务器，并向你提供报告。

## 总结与后续步骤

恭喜，你已通过 Copilot CLI使用 Playwright MCP服务器在真实浏览器中探索功能！回顾一下，你：

- 了解了模型上下文协议（MCP）以及 Copilot CLI如何使用它。
- 在尚未配置时添加了 Playwright MCP服务器。
- 请智能体驱动浏览器并探索筛选功能。

接下来，[创建 QA自定义智能体][next-lesson]，将技能和浏览器工具整合到专门角色中。

## 资源

- [MCP到底是什么，为什么每个人都在讨论？][mcp-blog-post]
- [Microsoft Playwright MCP服务器][playwright-mcp-server]
- [向 Copilot CLI添加 MCP服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
