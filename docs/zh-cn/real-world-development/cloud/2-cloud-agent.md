---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

可能几乎所有组织都面临技术债务问题：未解决的安全问题、需要更新的旧代码，或因为没有时间而长期堆积在待办事项中的功能请求。GitHub Copilot 云智能体可用于更新代码、添加功能等任务，并能以自主方式执行。智能体完成工作后，会生成一个供人类开发者审查的草稿拉取请求。这样可以卸载繁琐任务、加快开发进程，并使开发者能够专注于更宏观的事项。

你将与 Copilot 云智能体一起探索：

- 自定义用于生成代码的环境。
- 确信操作以安全方式执行。
- 清晰界定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 希望处理一些技术债务。最初承接网站首版开发的承包商将文档留成了一种不理想的状态——实际上完全缺失。作为第一步，他们希望为应用程序中的所有导出函数添加 TSDoc 文档注释。

此外，设计团队也准备改善游戏发现体验。他们希望每个游戏详情页面都能显示相关游戏，也就是同类别的其他作品，方便用户继续浏览。他们暂时不需要完善的实现，只希望获得可用于体验验收测试的内容。这一功能目前是阻塞项，但还有其他议题优先级更高。

这两项任务很容易长期被降级优先级，因此非常适合分配给 Copilot 云智能体。云智能体可异步完成任务，让开发者专注于其他工作，之后再审查 Copilot 的成果并确认一切符合预期。

## 介绍 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以在后台执行任务，方式与人类开发者类似。就像与人类协作一样，也可以通过多种方式使用，包括[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求来跟踪进度、设置环境并开始处理任务。你可以在会话仍在运行时或完成后查看。解决方案准备好供你审查时，Copilot 会在拉取请求中标记你！

## 清晰界定指令范围的重要性

GitHub Copilot 并不能省去思考。即使看似直接的操作，深入分析后也可能涉及复杂性，因此请[注意如何为 Copilot 云智能体界定任务范围][cloud-agent-best-practices]。可把它视为 AI结对编程伙伴：分阶段工作、持续学习、进行试验并适时调整。加入生成式 AI 并不会改变软件开发的基本原理。

## 此资源库中的自定义指令

前面的练习介绍了自定义指令以及它们如何指导 Copilot。如果你已经完成过自定义指令实践，应已看到 `.github/copilot-instructions.md` 的实际作用；如果没有，现在可以快速查看。将工作分配给 Copilot 云智能体之前，请只读浏览资源库中已有的指令文件，以便稍后观察它们的影响。

在资源库的 GitHub 网页界面中打开以下文件；如果 codespace 已在运行，也可以在其中打开：

- `.github/copilot-instructions.md` - 审查 **Code standards** 部分，尤其是 TypeScript 规范和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md` - 留意用于将这些指令限定到 `**/*.test.ts` 文件的 `applyTo` 前置元数据。

下一节将议题 `Code lacks documentation` 分配给云智能体时，请留意生成的拉取请求中的 TSDoc 文档注释、TypeScript 规范和注释标题；这些都来自这些指令文件。稍后的练习审查拉取请求时会再次指出。

## 为 Copilot 云智能体设置开发环境

无论由谁编写代码，通常都需要特定环境和一些设置脚本，以确保环境处于良好状态。将任务分配给执行类似 SWE 工作的 Copilot 时也是如此。

云智能体执行工作时使用 [GitHub Actions][github-actions] 作为环境。可通过创建在 `.github/workflows/copilot-setup-steps.yml` 中配置的[专用设置工作流][setup-workflow]来自定义该环境，它会在 Copilot 开始工作前运行。这样可确保智能体能够访问所需开发工具和依赖项。本实验已预先配置此工作流，以简化流程并支持本次学习体验。它会确保 Copilot 能访问 Node.js、项目依赖项、用于端到端测试的浏览器二进制文件，以及用于单个 Astro 应用的已迁移并初始化的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可通过资源库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设置为执行步骤所需的最低权限。Copilot 的操作会使用其自己的令牌。
    permissions:
      # 如果要在设置步骤中克隆资源库（例如安装依赖项），需要 `contents: read`权限。如果设置步骤不执行克隆，Copilot会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端 / 应用设置 - Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并初始化本地 SQLite数据库，以便构建和测试拥有数据。
      - name: Set up the database
        run: npm run db:setup
```

该工作流表面上与其他 GitHub 工作流相似，但有几个关键点：

- 它包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，该作业会先在 GitHub Actions 中执行。
- 留意 `workflow_dispatch` 触发器，它允许你从资源库的 **Actions** 选项卡手动运行工作流。这有助于测试工作流能否成功运行，而不必等待 Copilot运行。

## 添加文档

大家都理解文档的重要性，但大多数项目要么文档过时，要么干脆没有文档。这类技术债务往往得不到解决，会降低生产力，使维护代码库或引入新开发者变得更加困难。幸运的是，Copilot 擅长创建文档，因此这是一个适合分配给 Copilot 云智能体的议题。它会在后台生成所需文档。在后续练习中，你会回来审查其成果。

1. 在新的浏览器标签页中打开资源库的 github.com 页面。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建空白议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

  ![将 Copilot 分配到议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

  ![Copilot 分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的拉取请求（PR），其标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中暂时没有新 PR，请稍等片刻后刷新浏览器窗口。
12. 几分钟后，应能看到 Copilot 已创建待办事项列表。

> [!NOTE]
> Copilot 的待办事项列表可能需要几分钟才会在 PR 中出现。Copilot 正在创建环境（运行前面突出显示的工作流）、分析项目，并确定处理问题的最佳方法。

13. 审查列表及其计划完成的任务。
14. 在拉取请求时间线中向下滚动，应会看到 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的状态指示器。

16. 留意可在实时会话中滚动查看 Copilot 的工作过程，包括探索代码、理解现状、暂停思考并决定合适的计划，以及创建代码。

此过程可能需要几分钟。Copilot 云智能体的主要目标之一是异步执行任务，使你可以专注于其他事项。接下来会利用这一特性：既将另一个任务分配给 Copilot 云智能体，又将注意力转向编写代码，为应用添加功能。

## 在游戏详情页面添加相关游戏部分

如前所述，GitHub Copilot 云智能体的一大优势是可以分担工作：你专注于一组任务的同时，它负责另一组任务。虽然为设计团队添加相关游戏部分可能不会花费很长时间，但节省出的时间仍可用于其他任务。现在将它分配给 Copilot 云智能体！

1. 返回资源库的 github.com 页面。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为：`Show related games on the game details page`
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

  ![将 Copilot 分配到议题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

片刻之后，应会在议题的第一个评论中看到一组 👀，表示 Copilot 正在处理！

![Copilot 使用眼睛表情表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理你的第二个请求！Copilot 云智能体的工作方式与 SWE 类似，因此无需持续监控，只需在任务完成后审查即可。现在将注意力转向创建和使用自定义智能体。

## 总结与后续步骤

本课探索了 [GitHub Copilot 云智能体][copilot-agents]。借助云智能体，可将议题分配给 Copilot，使其异步执行任务。可以用它处理技术债务、创建新功能或协助将代码迁移到其他框架。

你探索了以下概念：

- 自定义用于生成代码的环境。
- 确信操作以安全方式执行。
- 清晰界定议题范围的重要性。
- 将议题分配给 Copilot。

云智能体正在后台勤奋工作，接下来可将注意力转向创建和使用自定义智能体。[Copilot 云智能体也可使用 MCP 服务器][cloud-agent-mcp]，并可获取在之前模块中探索的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
