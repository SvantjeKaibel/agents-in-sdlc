---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

将 GitHub Copilot置于代理模式后，它会自主工作：探索代码库、提出更改、编辑文件并运行命令。由于这些工作会在你的机器上实时发生，VS Code中的 Copilot Chat可实时展示智能体执行的每次工具调用和文件编辑。你可以内联审查每个差异、接受或拒绝单项更改，并通过后续提示词引导对话，在不离开编辑器的情况下优化或扩展工作。

在本练习中，你将：

- 实时监控无障碍智能体的工作。
- 审查并接受建议的文件编辑。
- 在会话进行中引导智能体，在高对比度模式旁添加浅色模式切换。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义智能体正在实现高对比度模式。工作进行时，设计团队又提出了额外请求：希望用户能切换浅色模式，以便默认主题过暗的用户使用。无需从头开始新对话，接下来可引导现有会话扩展工作。

## 监控 Copilot的进度

Copilot Chat视图会展示智能体执行的每一步，包括探索的文件、运行的命令和提出的编辑。每项文件编辑都会在聊天中以内联方式显示，并提供差异及 **Keep** / **Undo** 控件。

1. 返回练习 4中的 Copilot Chat视图。
2. 智能体工作时，滚动聊天以查看每次工具调用的结果。会看到文件读取、文件编辑以及它请求运行的终端命令。
3. 智能体提出文件编辑时，会内联显示差异：
    - 选择 **Keep**接受更改。
    - 选择 **Undo**还原更改，并让智能体重新尝试。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看本会话中智能体修改的完整工作集。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow**提示。只批准你认为安全的命令。

5. 等待智能体完成高对比度模式实现。应会看到一条总结所做更改的最终消息。

## 引导智能体添加浅色模式

高对比度模式已就位后，将在同一对话中扩展工作，添加浅色模式切换。由于继续使用同一个聊天会话，智能体会保留之前工作的全部上下文，包括修改过的组件、采用的样式方法以及建立的 local-storage模式。

1. 在 Copilot Chat输入框中发送以下后续提示词：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会从中断处继续，探索已完成的更改，并提出浅色模式的新增内容。
3. 和审查高对比度模式一样，审查每项新编辑。对每个差异使用 **Keep**或 **Undo**。
4. 如果智能体朝你不希望的方向推进，例如尝试以不理想的方式重构切换 UI，可选择聊天输入框旁的 **Stop**按钮停止它，然后发送澄清性的后续消息。

> [!TIP]
> 引导运行中的会话比从头开始更快。可使用后续提示词要求调整（例如“简化 CSS——使用 CSS变量而不是重复选择器”）、纠正方向（例如“不添加第三个切换控件，将浅色模式整合到现有设置面板中”），或扩展范围（例如“同时为两个切换控件添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查智能体涉及的全部更改。

1. 在 VS Code中打开 **Source Control**视图。
2. 审查已更改文件的完整列表。应能看到 Astro组件、样式以及相关测试的更新。
3. 打开几个已更改的文件并浏览差异。确认自定义智能体的无障碍模式已落实，包括 ARIA属性、键盘导航、语义化 HTML 和 local storage持久化。
4. 确信无误后，在 Source Control面板中暂存并提交更改。会在[下一课][next-lesson]中发布。

## 总结与后续步骤

你使用 Copilot Chat代理模式监控并引导了运行中的会话：审查每项落地的文件编辑、接受或拒绝更改，并发送后续提示词在不丢失上下文的情况下扩展工作。

在本课中，你探索了：

- 实时监控智能体工作。
- 接受或拒绝单项文件编辑。
- 使用后续提示词在会话进行中引导智能体。

在[下一课][next-lesson]中，你会将无障碍工作发布为拉取请求，并审查本地自定义智能体在本实验中产生的更改。

## 资源

- [VS Code中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
