---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几节练习中，你让 Copilot 云智能体分别承担了三个任务，以改善用户体验并添加功能。虽然云智能体可以异步、自主运行，但监控这些任务仍然非常重要。

GitHub.com 上的[智能体页面][agents-page]等工具可用于管理分配给云智能体的任务。在这个 Mission Control 中，可以看到所有包含未合并拉取请求的智能体任务，浏览已执行的操作，甚至引导正在进行的会话以调整工作方向。

在本课中，你将：

- 浏览智能体页面，监控云智能体任务。
- 引导运行中的会话，要求它增加新功能。

## 场景

分配智能体创建高对比度模式后，团队意识到添加浅色模式也是合适的。既然已经在更新网站样式并添加切换功能，顺便加入这项功能很合理。你希望引导智能体的工作，让它同时添加浅色模式和高对比度模式。

## 审查 Copilot 云智能体任务

接下来查看分配给 Copilot 云智能体的全部任务当前状态。

1. 导航到 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 留意主窗格和左侧窗格中的任务列表。应能看到已分配给 Copilot 的任务，包括：
    - 更新代码库文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务。审查 Copilot 已执行的任务，可能包括：
    - 从资源库检出代码。
    - 为 Copilot 创建环境。
    - 设置 MCP 服务器。
    - 执行各种步骤以完成分配的任务。

> [!NOTE]
> 根据 Copilot 工作状态和采用的方法，所列出的具体步骤可能有所不同。

4. 也请留意右侧显示的拉取请求（PR）窗格。借助它可以查看更多监控信息，包括 PR 和已更改的文件。

## 引导云智能体

既然已经查看了活动任务，接下来在 Copilot 处理高对比度模式时，请它同时包含浅色模式切换。

1. 选择与添加高对比度模式相关的会话。具体标题会因 Copilot 使用的名称及当前工作状态而异。

    ![Mission Control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它表示已完成设置并开始工作。当看到类似下面的消息时，说明已进入此状态。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示词：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![云智能体任务页面中的截图，突出显示 steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示词。
5. 留意 Copilot 如何确认提示词，并将其纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 会开始处理更新后的任务！它会在完成发送消息时正在执行的步骤后，将新请求纳入工作流程。

和之前一样，此过程需要几分钟，正好可以暂停并回顾迄今为止学到和探索的内容。

## 总结与后续步骤

本课探索了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心枢纽。借助这个 Mission Control，可以跟踪所有活动和已完成任务，审查正在执行的工作，甚至重定向运行中的任务以调整范围或提供更多指导。

你探索了以下概念：

- 探索 Mission Control 和智能体页面，以监控云智能体任务。
- 重定向运行中的会话，要求它增加更多功能。

随着 Copilot 完成无障碍功能的工作，接下来可将注意力转向[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
