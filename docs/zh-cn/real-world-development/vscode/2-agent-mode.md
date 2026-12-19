---
title: "练习 2 - 使用 Copilot 代理模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用程序最简单的更新通常也需要修改多个文件，并执行运行测试等操作。作为开发者，通常需要逐一定位所需文件、进行修改、运行测试、调试、找出遗漏的文件，再次更新……这一过程会不断重复。

这正是 Copilot 代理模式发挥作用的地方。

Copilot 代理模式旨在 IDE 中更自主地行动。它的行为与开发者相似：首先探索现有项目结构，执行必要的更新，运行测试等任务，并自动修复发现的错误。接下来探索如何使用代理模式为网站引入新功能。

> [!NOTE]
> 虽然名称相似，代理模式和云智能体面向两类不同体验。代理模式在 IDE 中执行任务，可实现快速反馈和交互；云智能体则像团队成员一样异步工作，通过议题和拉取请求与你协作。

在本练习中，你将了解：

- Copilot 代理模式如何探索项目、识别相关文件并进行协调更改。
- GitHub Copilot 代理模式如何跨 UI 和数据层实现新功能。
- 如何在合并到代码库之前审查 Copilot 代理模式生成的更改和测试。

## 场景

随着游戏数量增加，希望用户能够按类别和发布者筛选。你已在上一练习中添加 publishers 辅助函数，现在将使用 Copilot 代理模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

在开始更改前，先探索 Tailspin Toys 网站以了解其当前功能。

该网站是面向桌游开发者主题的众筹平台，可列出游戏并显示其详情。它是一个单体 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库，不包含独立的后端 API 或客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/`，任何交互性都通过使用标准 DOM API 的小范围 Astro `<script>` 添加。

### 启动网站

为方便运行网站，项目提供了 `npm run dev`任务，可启动单个 Astro 开发服务器。可在 GitHub Codespace 中按以下步骤运行：

1. 返回 codespace。完成上一练习后，应已回到 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）在 Codespace 中打开新终端窗口。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器准备就绪后，应会看到提示 URL 的横幅，类似：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果打开对话框提示在浏览器中打开 `http://localhost:4321`，请选择 **x**关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），在终端中选择 Astro服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 使用 codespace 时，在 Codespace终端中选择 localhost URL 链接会自动跳转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是指向托管网站服务器的 codespace 私有隧道！

### 浏览网站

网站运行后，可浏览其功能。主要功能包括：

- **Home Page**：显示带标题、图片和说明的桌游列表。
- **Game Details Page**：选择游戏后，会进入详情页面，查看游戏标题、说明、发布者和类别等更多信息。

## 使用 Copilot 浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始全新对话。模式和模型选择因练习而异；关键步骤会在相应位置说明。

网站的初始实现已可正常运行，但希望通过添加新功能进行增强。先从审查待办事项开始。通过模板设置项目时，会自动创建议题待办事项；请 GitHub Copilot 为你展示这些条目。

1. 在 Chat视图的智能体下拉列表中选择 **Agent**。**Agent** 智能体会自主规划并跨文件实现更改、运行终端命令并调用工具。

   ![截图显示聊天视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并未表示更偏好某个模型。构建工作坊时使用的是 Claude Sonnet 4.5，因此示例也以此为准。希望收到的代码建议足够一致，以确保良好体验。不过，由于 LLM具有概率性，收到的建议可能与工作坊中的说明有所不同。这完全正常且预期之中。

> [!NOTE]
> 由于 LLM具有概率性，Copilot可能使用其他 MCP 命令，但仍应能完成任务。

3. 将以下提示词发送给 Copilot，询问议题待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**运行列出全部议题的命令。
5. 审查生成的议题列表。

留意 Copilot如何根据它认为对用户最有价值的事项为你优先排序。

## 审查指令文件

在让智能体生成代码之前，适合审查将用于向 Copilot 提供工作上下文的指令文件。接下来会使用[用户界面（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)文件，其中包含为网站添加功能时应遵循的上下文。

1. 在 codespace 中导航到 `.github/instructions/ui.instructions.md`。
2. 留意其中关于如何添加功能的整体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍性原则。
   - 指向不同文件类型的具体指令文件的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指令文件允许引用其他指令文件和项目中的文件。路径相对于指令文件所在位置。这样可以复用指令，将复杂指令拆分为更易管理的小块，并提供示例和模板。

## 实现筛选功能

要完成筛选，应用程序至少需要进行三项独立更新：

- 在数据层（`src/lib/`）中添加或完善剩余筛选逻辑
- 为筛选行为添加或更新测试
- 更新游戏列表页面以引入筛选 UI

此外，合并到代码库前必须运行测试且测试全部通过。Copilot 代理模式可以为你完成这些任务！接下来添加功能。

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，再选择 **ui** 指令文件。

   ![截图显示选择 UI 指令文件的示例](../../../_images/ex3-select-instructions-file.png)

3. 确保聊天视图的智能体下拉列表仍选择 **Agent**。

   ![截图显示聊天视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

4. 确保模型仍选择 **Claude Sonnet 4.5**。
5. 根据待办事项中的相关议题要求提示 Copilot 实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 首先如何探索项目、定位与所需功能相关的文件。应能看到它找到数据层辅助函数、UI 和测试，然后开始修改文件并运行测试。

   ![截图显示 Copilot 正在探索项目文件](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行探索项目、修改文件和运行测试等多项任务。根据任务复杂度和代码库规模，此过程可能需要几分钟。在此过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有更改都会分别提供 **Keep** 或 **Undo**；无需在工作进行时逐一选择。

7. 根据 Copilot 提示，选择 **Continue**运行测试。

   ![截图显示 Copilot Chat 窗格询问用户是否确认运行测试的对话框](../../../_images/ex3-agent-mode-run-tests.png)

8. 此过程可能会出现暂停，甚至看到部分测试失败。这完全可以接受！Copilot 会在代码生成和测试之间反复迭代，直到完成任务且未检测到错误。

   ![截图显示 Copilot 代理模式的完整聊天会话](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 浏览生成的代码，检查潜在问题。

> [!CAUTION]
> 请记住，审查 Copilot 或任何 AI 工具生成的代码始终很重要。

10. 返回正在运行的网站浏览器，探索新增功能！
11. 确信一切正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结与后续步骤

恭喜！在本练习中，你已探索如何使用 GitHub Copilot 代理模式为 Tailspin Toys 网站添加新能力，并了解：

- GitHub Copilot 代理模式如何跨 UI 和数据层实现新功能。
- Copilot 代理模式如何探索项目、识别相关文件并进行协调更改。
- 如何在合并到代码库之前审查 Copilot 代理模式生成的更改和测试。

现在[使用 Playwright MCP服务器测试功能][next-lesson]并为它创建拉取请求。

### 附加探索练习 - 实现分页

随着游戏列表不断增长，需要启用分页。使用本练习中学到的技能，提示 Copilot 更新网站以实现分页。代码方面需要考虑：

- 遵循现有最佳实践，包括使用现有指令文件。
- 确信如何实现分页；决定是否允许用户选择页面大小，还是使用硬编码大小。
- 编写提示词时，为 Copilot 提供所需指导，以实现你期望的结果。
- 可能需要与 GitHub Copilot迭代，提出修改并提供上下文。这是与 Copilot协作的正常流程！

## 资源

- [Copilot ask、edit 和 agent 模式：作用与适用场景][choose-mode]
- [VS Code中的代理模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
