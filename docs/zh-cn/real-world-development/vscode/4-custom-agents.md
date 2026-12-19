---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]可让你创建专门针对开发工作流中特定任务或领域的 AI 助手。通过在资源库的 `.github/agents` 文件夹中使用 Markdown 文件定义智能体，可以为 Copilot 提供聚焦的指令、最佳实践、编码模式和领域知识，引导它更有效地完成特定类型的工作。团队可以将专业知识固化为可复用智能体，例如强制遵循 [WCAG][wcag] 合规要求的无障碍智能体、遵循安全编码实践的安全智能体，或维持一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents` 文件夹中的 Markdown 文件或全局 `~/.copilot/agents` 中的文件定义。每个文件都有至少包含 `name` 和 `description` 的 YAML 前置元数据，随后是定义智能体行为、专长和指令的 Markdown提示词。

### 自定义智能体与智能体技能的比较

自定义智能体与[智能体技能][agent-skills-concept]存在一定的逻辑重叠。两者主要都通过 Markdown 文件定义，并用于告诉 AI 如何执行操作。最清晰的区分方式是：**自定义智能体**是工作执行者，而**技能**是工具。

自定义智能体拥有自己的上下文窗口，并可在执行工作时编排技能乃至其他智能体。在本实验中，无障碍自定义智能体会根据无障碍指南审查和更新网站；执行工作时，它可以调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一的“正确”方式。与 AI 相关的所有事情一样，都应进行测试和迭代，以找到适合环境和场景的方案。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于确保众筹平台对所有用户都可访问，无论用户的视觉能力或偏好如何。最近的用户反馈表明，由于文本与背景色对比不足，一些用户觉得当前深色主题难以阅读。为解决这一无障碍问题，设计团队要求实现可开关的高对比度模式。

由于无障碍性至关重要，你希望尽快完成实现。接下来将使用自定义智能体生成相应功能。

在本练习中，你将：

- 审查现有的无障碍自定义智能体。
- 在 Copilot Chat中使用无障碍智能体实现高对比度模式。

## 审查无障碍自定义智能体

资源库中已创建了一个无障碍自定义智能体。现在审查其内容，了解它将如何指导 Copilot。

返回 codespace，打开终端，并从 `main`切出一个用于无障碍工作的全新分支（筛选 PR与本练习保持分开）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 留意包含 `name` 和 `description`字段的 YAML前置元数据。

> [!CAUTION]
> 自定义智能体必须包含带有 `name` 和 `description`的前置元数据。

3. 浏览并审查后续章节，包括：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript代码示例。
   - 常见陷阱和错误列表。

## 在 Copilot Chat中使用自定义智能体

VS Code会在 Copilot Chat视图底部的智能体下拉列表中显示 `.github/agents`中定义的每个自定义智能体。可以选择自定义智能体，将聊天会话限定在该智能体的指令和工具范围内。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始全新对话。模式和模型选择因练习而异；关键步骤会在相应位置说明。

1. 如果尚未选择，在聊天视图的智能体下拉列表中选择 **Agent**。

   ![截图显示聊天视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

2. 在聊天视图底部选择智能体下拉列表（其中会显示当前智能体；默认是 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 将以下提示词发送给无障碍智能体：

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat会开始工作：探索代码库、提出更改并应用编辑到项目文件。每项编辑都会在聊天中以内联方式显示，并包含文件路径和可审查的差异。
6. 编辑落地后，顶部的 **Files changed** 指示器会更新，以便查看智能体在本会话中修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot会真正修改资源库：工作时可能编辑现有 Astro组件、CSS 和相关测试。

稍后的练习会审查并引导这项运行中的工作。

## 总结与后续步骤

本课探索了 GitHub Copilot 中的[自定义智能体][custom-agents]——它们是针对特定任务和领域量身定制的专用 AI 助手。借助自定义智能体，可以将团队的专业知识和标准固化为可复用智能体，引导 Copilot 更有效地完成特定类型的工作。

你探索了以下概念：

- 自定义智能体如何定义。
- 在 Copilot Chat代理模式中使用自定义智能体。

接下来，你会[监控和引导智能体的工作][next-lesson]：在更改发生时审查，并向同一会话添加浅色模式切换。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE 中创建自定义智能体][creating-custom-agents-ide]
- [VS Code中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot上的自定义智能体][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP服务器测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
