---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作成果

在本实验中，你已让 GitHub Copilot 完成多项任务，涵盖改善用户体验和添加功能。你让 Copilot 为代码添加文档，为设计团队构建相关游戏功能，并实现包括高对比度和浅色模式切换在内的无障碍功能。接下来审查代码更改，并在必要时向 Copilot 提供反馈以改善其成果。

### 场景

正如此前多次强调的那样，软件设计和 DevOps 的基本原理不会因生成式 AI 的加入而改变。始终应审查生成的代码，并按正常的 DevOps 流程处理。在此基础上，先审查 GitHub Copilot 生成的文档、相关游戏功能和无障碍功能建议，再向团队其余成员开放审查。

## 安全与 GitHub Copilot 云智能体

由于 Copilot 云智能体会在无人监督的情况下异步执行任务，因此已设置相应安全约束以确保工作安全，包括：

- Copilot 对资源库只有读取权限，对用于编写代码的分支只有写入权限。
- 云智能体在 GitHub Actions 中运行，并会创建独立、临时的工作环境。
- 所有 GitHub Actions 工作流都需要人工批准后才能运行。
- 默认情况下，[外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

首先探索 GitHub Copilot 云智能体生成的第一个拉取请求（PR），即为代码添加文档。可通过 github.com 上的标准 PR 界面完成。

> [!NOTE]
> 浏览 PR 时可能会看到 Copilot 被防火墙阻止的警告。这是**预期行为**；默认情况下，Copilot 对外部资源（包括对外部 MCP 服务器的调用）的访问受到限制。如有需要，可[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 返回资源库的 github.com 页面。
2. 选择 **Pull Requests** 打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation** 或更具体描述的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会包含 **[WIP]** 标记。如遇此情况，请等待 Copilot 完成工作。这可能需要几分钟，可利用这段时间休息或回顾所学内容。

4. 拉取请求准备好后，选择 **Files changed**选项卡并审查更改。

    ![Files changed选项卡](../../../_images/shared-pr-files-changed.png)

5. 浏览新更新的代码，其中应包含新创建的 TSDoc 文档注释和其他文档。具体更改可能有所不同。

    浏览更改时，请留意 TSDoc 文档注释、TypeScript 规范和注释标题；这些都来自练习 2 开始时审查的自定义指令文件。

6. 审查更新且确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 应会看到某些工作流正在等待批准的指示器。
8. 如果工作流正在等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应会进入拉取请求检查队列。若一切正常，单个 Astro 应用的项目检查应会通过。此过程可能需要几分钟。

## 向 GitHub Copilot 请求更改

与拉取请求中的 Copilot 协作并非单向过程。可以像标记团队其他成员一样，在 PR 中的评论或代码行内评论中标记 Copilot。Copilot 会看到这些评论，并触发另一个会话以处理它们。由于结果具有非确定性，无法给出固定的指令文本。下面是一些可要求 Copilot 更新的示例：

- 在每个代码文件顶部添加简要说明用途的注释标题。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，说明 Astro 应用的结构。

1. 添加评论，请求对生成的文档进行更改，并像标记任意用户一样标记 **@copilot**。可使用上述示例之一，也可以提出希望 Copilot 在代码库中实施的其他文档改进建议。
2. 选择 **View Session**，观察 Copilot 完成工作。留意 Copilot 如何启动新会话以进行更新。
3. 可选择 **Back to pull request** 返回拉取请求。

    ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，拉取请求中应会出现新的提交。
5. 选择 **Files changed**选项卡审查更改。

可以继续迭代，直到满意为止。满意后，可将 PR 从草稿状态转换为就绪状态，然后合并到 main 分支。

![将 PR 转换为就绪状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

接下来返回 Copilot 为解决“在游戏详情页面显示相关游戏”议题而生成的 PR。

1. 在 GitHub.com 中返回资源库。
2. 选择 **Pull Requests**选项卡。
3. 选择标题类似于 **Show related games on the game details page** 或更具体描述的 PR。
4. 选择 **Files changed**选项卡审查其生成的代码。
5. 审查更新且确认无误后，返回 **Conversation**选项卡并向下滚动。
6. 应会看到某些工作流正在等待批准的指示器。
7. 如果工作流正在等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8. 工作流应会进入拉取请求检查队列。若一切正常，单个 Astro 应用的项目检查应会通过。此过程可能需要几分钟。
9. **可选：**可切换到 Codespace 中的此分支，手动测试相关游戏功能。导航到 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！与之前一样，可以迭代地与 Copilot 云智能体协作，请求更新。例如，可能希望调整显示多少款相关游戏，或确保添加注释标题和 TSDoc 文档注释（请记住，自定义指令更新前就已分配此任务！）。与之前一样，可以在 **Conversation**选项卡中添加新评论提出这些请求，Copilot 会看到评论并启动新会话。

## 审查无障碍功能

最后，审查使用自定义无障碍智能体实现的无障碍功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 在 Mission Control 中要求的浅色模式。

1. 在 GitHub.com 中返回资源库。
2. 选择 **Pull Requests**选项卡。
3. 选择标题类似于 **Add high contrast mode to website** 或更具体描述的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会包含 **[WIP]** 标记。如果是，请等待 Copilot 完成工作，可能需要几分钟。

4. 选择 **Files changed**选项卡审查其生成的代码。
5. 审查实现时，特别留意：
   - 用于切换模式的切换 UI 组件
   - 用于持久保存用户偏好的 local storage
   - 高对比度模式和浅色模式的 CSS 或样式更改
   - 无障碍属性（ARIA 标签、键盘导航等）
   - 管理模式切换的任何 JavaScript/TypeScript代码

6. 审查更新且确认无误后，返回 **Conversation**选项卡并向下滚动。
7. 应会看到某些工作流正在等待批准的指示器。
8. 如果工作流正在等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应会进入拉取请求检查队列。若一切正常，单个 Astro 应用的项目检查应会通过。此过程可能需要几分钟。
10. **可选：**可切换到 Codespace 中的此分支，手动测试无障碍功能。导航到 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，并在浏览器中测试高对比度和浅色模式切换，确保其按预期工作且页面重新加载后仍可保留设置。

留意自定义无障碍智能体如何引导 Copilot 按照无障碍最佳实践实现这些功能。如果发现任何无障碍问题或改进点，可像在之前 PR 中一样，在评论中标记 **@copilot** 请求更新。

## 可选练习 - 继续委派

当能够交付真实待办事项并将注意力转向其他工作时，云智能体的效果最佳。可尝试在资源库中再创建几个议题并分配给 Copilot。一些建议：

- 在游戏详情页面创建支持者兴趣表单。
- 在游戏列表页面实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成 Cloud 智能体学习路径。在这些课程中，你：

- **检查了此资源库附带的自定义指令文件**，以便稍后观察其对云智能体输出的影响。
- **将议题分配给 Copilot 云智能体**，并观察它设置环境、制定计划并异步执行。
- **创建并使用了一个无障碍自定义智能体**，添加高对比度和浅色模式切换。
- **将 Copilot 智能体页面作为 Mission Control**，监控并在运行过程中引导无障碍会话。
- **审查并迭代了云智能体的拉取请求**，通过标记 `@copilot` 请求更改并批准工作流。

## 审查与后续步骤

你已完成 Cloud 智能体学习路径。如果希望继续探索，其他学习路径可以补充你在此处练习的内容：

- 🖥️ **[VS Code 学习路径](../../vscode/)** — 直接在 IDE 中探索 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 学习路径](../../cli/)** — 在终端中交付两个经过审查的更改，使用 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，并可选择通过 `/delegate` 桥接回云智能体。

在自己的资源库中，可尝试以下后续事项：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
