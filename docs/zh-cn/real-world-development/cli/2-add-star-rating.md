---
title: "课程 2 - 添加星级评分：快速实现"
description: "使用 Copilot CLI 对游戏卡片进行小幅修改，在转发的浏览器中审查结果，并合并第一个拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已安装 Copilot CLI并尝试了一次对话，现在是时候对项目进行第一次修改了。保持改动小而明确：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示。接下来请智能体展示评分、审查更改并合并第一个拉取请求。

在本课中，你将：

- 在功能分支上开始一次聚焦的 Copilot对话。
- 请智能体对项目进行小幅修改。
- 使用 `/diff`审查更改。
- 运行应用，在转发的浏览器中确认修改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys中的每款游戏都可以拥有星级评分，而且游戏详情页面已经显示该评分。不过，主页上的游戏卡片只显示标题、类别、发布者和说明。作为热身练习，你将让智能体在每张卡片上显示现有评分；这是一次小型且独立的修改，非常适合第一次会话。

## 对话的组成

**对话**是你使用 Copilot CLI处理任务的地方。与 Copilot app不同，普通 CLI对话使用终端中当前检出的资源库和 Git分支，不会创建专用工作树。保存对话后可以稍后继续同一讨论，而文件和分支仍是磁盘上的普通 Git状态。

对话中会看到三类内容：你的提示词和智能体响应、智能体探索和编辑文件时的工具活动，以及可通过 `/diff`检查的更改。

## 开始对话并请求更改

先开始一个新对话以实现功能。

1. 返回 Codespace。
2. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果尚未启动 Copilot，请运行：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new`并按 <kbd>Enter</kbd>，确保已开始新会话。
5. 使用以下提示词请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot会探索项目、定位用于显示游戏详情的文件，并创建必要代码。你已通过 Copilot CLI添加了新功能！

## 审查差异

即使是小改动，合并前也应审查所有 AI生成的更改。接下来就在 Copilot CLI中探索更改。

1. 输入 `/diff`并检查每个已更改文件。
2. 确信存在评分时卡片会显示数字评分，`starRating`为 `null`时会显示 `No rating yet`。
3. 确信测试覆盖了两种状态。
4. 审查 Copilot运行的检查结果，并请它修复失败项。
5. 审查完成后，按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> 与所有生成式 AI工具一样，Copilot具有概率性而非确定性，具体代码可能有所不同。应审查行为，而不要期待唯一精确实现。

## 检查更改

当然，不应只阅读代码就假设其正常工作。请 Copilot启动网站，以便在 Codespaces转发的浏览器中检查更新后的用户界面（UI）。

1. 请 Copilot启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces报告端口 `4321`可用时，选择 **Open in Browser**。
3. 确信游戏卡片会按满分五分显示评分。
4. 返回 Copilot并请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

现在功能已创建！接下来创建拉取请求（PR），将新代码合并到项目。

1. 请默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI创建 PR时会推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择 Copilot CLI显示的 URL，打开 PR。
4. 审查已更改文件和检查项。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结与后续步骤

恭喜！你已使用 GitHub Copilot CLI交付第一个更改！具体而言，你：

- 在功能分支上开始了一次聚焦的 Copilot对话。
- 指示智能体对游戏卡片进行小幅修改。
- 使用 `/diff`审查了更改。
- 运行应用，在转发的浏览器中确认星级评分。
- 创建并合并了第一个拉取请求。

接下来，[从筛选议题出发，使用 Plan 和 Autopilot模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
