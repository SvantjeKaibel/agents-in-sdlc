---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]可让你创建专门针对开发工作流中特定任务或领域的 AI 助手。通过在资源库的 `.github/agents` 文件夹中使用 Markdown 文件定义智能体，可以为 Copilot 提供聚焦的指令、最佳实践、编码模式和领域知识，引导它更有效地完成特定类型的工作。团队可以将专业知识固化为可复用智能体，例如强制遵循 [WCAG][wcag] 合规要求的无障碍智能体、遵循安全编码实践的安全智能体，或维持一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents` 文件夹中的 Markdown 文件或全局 `~/.copilot/agents` 中的文件定义。每个文件都有至少包含 `name` 和 `description` 的 YAML 前置元数据，随后是定义智能体行为、专长和指令的 Markdown 提示词。

### 自定义智能体与智能体技能的比较

自定义智能体与[智能体技能][agent-skills-concept]存在一定的逻辑重叠。两者主要都通过 Markdown 文件定义，并用于告诉 AI 如何执行操作。最清晰的区分方式是：**自定义智能体**是工作执行者，而**技能**是工具。

自定义智能体拥有自己的上下文窗口，并可在执行工作时编排技能乃至其他智能体。在本实验中，无障碍自定义智能体会根据无障碍指南审查和更新网站；执行工作时，它可以调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一的“正确”方式。与 AI 相关的所有事情一样，都应进行测试和迭代，以找到适合环境和场景的方案。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

你将通过自定义智能体探索以下内容：

- 自定义智能体如何定义。
- 将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于确保众筹平台对所有用户都可访问，无论用户的视觉能力或偏好如何。最近的用户反馈表明，由于文本与背景色对比不足，一些用户觉得当前深色主题难以阅读。为解决这一无障碍问题，设计团队要求实现可开关的高对比度模式。

由于无障碍性至关重要，你希望尽快完成实现。接下来将使用自定义智能体生成相应功能。

## 审查无障碍自定义智能体

资源库中已创建了一个无障碍自定义智能体。现在审查其内容，了解它将如何指导 Copilot。

返回 codespace，然后审查无障碍自定义智能体文件：

1. 打开 `.github/agents/accessibility.md`。
2. 留意其中包含 `name` 和 `description` 字段的 YAML 前置元数据。

> [!CAUTION]
> 自定义智能体必须包含带有 `name` 和 `description` 的前置元数据。

3. 浏览并审查后续章节，包括：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript代码示例。
   - 常见陷阱和错误列表。

## 创建并分配议题

Mission Control 是管理环境中所有智能体工作的中心位置。你可以将任务分配给 Copilot 云智能体、监控任务，甚至重定向任务并提供更多指导。现在先分配一个任务，让智能体创建高对比度模式。

1. 导航到资源库。
2. 选择 Issues 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建空白议题。
5. 将 **Title** 设置为 `Add high contrast mode to website`。
6. 将 **Description** 设置为：

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。
9. 从智能体列表中选择 **Accessibility agent**。

    ![云智能体分配界面，突出显示自定义智能体和无障碍智能体](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 会在后台开始处理任务！

## 总结与后续步骤

本课探索了 GitHub Copilot 中的[自定义智能体][custom-agents]——它们是针对特定任务和领域量身定制的专用 AI 助手。借助自定义智能体，可以将团队的专业知识和标准固化为可复用智能体，引导 Copilot 更有效地完成特定类型的工作。

你探索了以下概念：

- 自定义智能体如何定义。
- 将任务分配给自定义智能体。

Copilot 正在着手实现高对比度模式，接下来可将注意力转向从 Mission Control [监控和引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [准备在组织中使用自定义智能体][org-custom-agents]
- [准备在企业中使用自定义智能体][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
