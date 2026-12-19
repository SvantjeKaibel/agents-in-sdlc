---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：代理模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你刚刚使用代理模式构建了筛选功能。在创建拉取请求之前，应确认它确实能在浏览器中正常工作。无需亲自逐项点击应用，只需连接 **Playwright MCP 服务器**，让 Copilot 驱动真实浏览器测试功能，然后发布分支并创建 PR。

在本练习中，你将：

- 了解模型上下文协议（MCP）以及 MCP 服务器如何通过新工具扩展 Copilot；
- 将 Playwright MCP 服务器添加到工作区；
- 请 Copilot 使用它在浏览器中手动测试筛选功能；
- 发布分支并为筛选工作创建拉取请求。

## 什么是模型上下文协议（MCP）？

代理模式能够触及编辑器之外时，其能力会大幅增强。模型上下文协议（MCP）是 Copilot实现这一点的方式，它为智能体与外部工具和服务通信提供了标准方法。

![示意图展示代理模式的内部工作方式，以及它如何与上下文、LLM 和工具交互，包括 MCP 服务器和 VS Code扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

[模型上下文协议（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) 为 AI 智能体提供了与外部工具和服务通信的方式。通过 MCP，AI 智能体可以实时与外部工具和服务通信，从而使用资源访问最新信息，并使用工具代你执行操作。

这些工具和资源通过 MCP 服务器访问；MCP 服务器充当 AI 智能体与外部工具和服务之间的桥梁。MCP 服务器负责管理 AI 智能体与外部工具（例如现有 API 或 NPM 包等本地工具）之间的通信。每个 MCP 服务器都代表 AI 智能体可访问的一组不同工具和资源。

一些常见的 MCP服务器包括：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：此服务器提供一组用于管理 GitHub 资源库的 API。它允许 AI 智能体执行创建新资源库、更新现有资源库以及管理议题和拉取请求等操作。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：此服务器使用 Playwright 提供浏览器自动化功能。它允许 AI 智能体执行导航到网页、填写表单和选择按钮等操作。

还有许多其他 MCP 服务器，可提供对不同工具和资源的访问。GitHub 维护[MCP 注册表](https://github.com/mcp)，以提升生态系统的可发现性和贡献便利性。

> [!CAUTION]
> 就安全性而言，应像对待项目中的其他依赖项一样对待 MCP服务器。使用 MCP服务器前，请仔细审查其源代码、核实发布者，并考虑安全影响。只使用可信的 MCP服务器，并谨慎授予对敏感资源或操作的访问权限。

## 审查 MCP 配置

`.vscode/mcp.json` 文件用于配置此 VS Code 工作区中可用的 MCP服务器。

1. 在 codespace 中打开 `.vscode/mcp.json`。
2. 应能看到已为你配置的 `github`服务器：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

此 `github`条目随项目模板一起提供，这也是 Copilot能够在上一练习中读取议题待办事项的原因。它使用[远程 GitHub MCP服务器][remote-github-mcp-server]，无需在本地安装任何内容；VS Code通过 HTTP连接到服务器，并会在 Copilot首次使用其工具时提示你使用 GitHub身份验证。

## 添加 Playwright MCP服务器

现在添加第二个服务器。[Playwright MCP服务器][playwright-mcp-server]为 Copilot提供可控制的浏览器，这正是测试功能所需。

1. 在 `.vscode/mcp.json`中，与 `github`并列添加 `playwright`条目，使文件如下所示：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. 保存文件。

与远程 `github`服务器不同，`playwright`是**本地**服务器：VS Code通过运行 `npx @playwright/mcp@latest`在你的机器上启动它。`--headless`标志告诉 Playwright 在无可见窗口的情况下运行浏览器；codespace没有桌面环境时必须使用此选项。

> [!NOTE]
> Tailspin Toys项目已使用 Playwright进行端到端测试，因此 Playwright所需浏览器通常已安装。如果 Copilot稍后报告缺少浏览器，请让它运行 `npx playwright install chromium`，然后重试。

## 启动并信任服务器

VS Code会**按需**启动 MCP服务器：Copilot首次需要某个服务器的工具时，VS Code会启动它并询问你是否确认信任。

1. 在 `.vscode/mcp.json`中，`playwright`条目上方会出现 **Start** 操作。选择它立即启动服务器，并确认配置正确。
2. 如果 VS Code询问是否信任服务器，请审查配置并选择信任，以便服务器启动。

手动启动是可选的；若跳过此步，VS Code会在下一步骤 Copilot首次需要其工具时启动服务器并提示你信任。

## 测试筛选功能

[Playwright MCP服务器][playwright-mcp-server]为 Copilot提供可驱动的真实浏览器。无需亲自逐项点击应用来检查成果，智能体可以打开页面、导航、应用筛选器并把结果反馈给你，然后总结所见。这是在不离开对话的情况下，最快确认功能是否按预期工作的方式。

在底层，Playwright MCP服务器根据页面的[无障碍树][playwright-mcp-server]而不是截图运行。这意味着智能体通过结构化、带标签的元素（按钮、链接、列表项）进行推理，方式与无障碍技术相同，因此快速功能检查也可兼作轻量级无障碍检查。

服务器已连接且应用正在运行后，请 Copilot运行刚构建的筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot 会通过 Playwright MCP服务器启动浏览器，逐步执行操作，并报告发现的内容。请根据议题中的验收标准核对摘要；如果发现异常，请提出后续问题或将代码退回修复，再创建拉取请求。

> [!NOTE]
> 本测试要求应用运行在 `http://localhost:4321`。如果已停止开发服务器，请在发送提示词前重新启动。Copilot首次使用 Playwright MCP服务器时可能需要下载浏览器；如果报告缺少浏览器，请让它运行 `npx playwright install chromium`后重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

既然已确认功能正常，就可以创建拉取请求（PR），由团队审查。第一步是发布 `filtering-vscode`分支。

1. 导航到 codespace中的 **Source Control**面板，并审查 Copilot 所做的更改。
2. 选择 **+**图标暂存更改。
3. 使用 **Sparkle**按钮生成提交消息。

   ![截图显示 Source Control面板中的更改](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**将分支推送到资源库。

## 创建拉取请求

创建拉取请求的方法有多种，包括通过 github.com 和 GitHub命令行界面（CLI）。由于已经在使用 GitHub Copilot，接下来让它代为创建 PR！它可以查找相关议题，并关联到该议题创建 PR。

1. 导航到 Copilot Chat面板，选择 **New Chat**开始新会话。
2. 确信在智能体下拉列表中已选择 **Agent**，以便 Copilot使用 GitHub工具。
3. 请 Copilot为你创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据提示选择 **Continue**，允许 Copilot执行收集信息和操作所需的任务。它首次使用 GitHub工具时可能提示进行 GitHub身份验证；按照提示允许即可。
5. 留意 Copilot如何搜索议题、找到正确议题并创建 PR。
6. 选择 Copilot生成的链接审查拉取请求，但请**暂时不要合并**。

## 总结与后续步骤

恭喜！在本练习中，你：

- 了解了模型上下文协议（MCP）以及 MCP服务器如何通过新工具扩展 Copilot；
- 将 Playwright MCP服务器添加到工作区；
- 在交付前使用它在浏览器中手动测试筛选功能；
- 发布分支并为筛选工作创建拉取请求。

你使用 MCP服务器来*测试*功能，但 MCP只是扩展 Copilot的一种方式。接下来，[创建自定义智能体][next-lesson]，为无障碍审查等聚焦任务简化流程。

## 资源

- [MCP到底是什么，为什么每个人都在讨论？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code中的 MCP服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
