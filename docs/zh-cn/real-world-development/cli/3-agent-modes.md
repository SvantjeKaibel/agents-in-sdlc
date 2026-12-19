---
title: "课程 3 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 达成方法共识，使用 Autopilot根据议题构建筛选功能，并在 Interactive模式中审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们刚才向项目添加了一个小功能，但较大的更改需要更稳健的流程。幸运的是，GitHub Copilot CLI可与组织现有流程配合，确保我们以正确方式构建正确内容。这是多节课程中的第一节，你将遵循典型的智能体驱动开发流程：先从议题生成新功能，确保代码有效、功能符合预期，最终成功合并到项目。

> [!NOTE]
> 在推进功能工作流时，你会使用同一个对话和分支。通常，处理不同文件类型时会使用不同分支或 PR，但这里会采用简化方式，让你聚焦核心概念。

在本课中，你将：

- 从 GitHub议题开始一个新的 Copilot对话。
- 在 Plan模式中确定需求。
- 使用 Autopilot模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续该功能时，还会更新资源库指令、自定义现有的 `quality-checks`技能、添加 MCP验证、创建 QA智能体，并创建功能 PR。

## 场景

Tailspin Toys的目录不断增长，访问者需要按类别和发布者筛选游戏。待办事项议题描述了功能，但在编码前仍需就类别组合等细节达成一致。接下来使用 Plan模式解决这些决定，再通过 Autopilot授权范围受控的实现。

## 背景

将 AI编码智能体引入开发流程不会改变基本原理，反而会让这些原理更加重要！大多数开发者遵循如下流程：

1. 从描述待办事项的议题出发。
2. 制定需要构建的计划。
3. 构建并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 经审查且持续集成流程成功后合并代码。

> [!NOTE]
> 具体细节因团队和组织而异，但多数流程都会与上述主题相似。

坚持这种标准方法，可确保 AI生成的代码满足既定需求，并经历与手写代码相同的验证过程。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换模式：

- **Interactive**：你与智能体协作。智能体提出更改，并在继续前等待你的输入。
- **Plan**：智能体先制定计划，不允许编辑项目文件。
- **Autopilot**：智能体自主工作，包括编写代码、运行测试并迭代，直至任务完成。

先进入 Plan模式，审查计划，然后使用 Autopilot实现。

## 从议题出发

开始筛选工作前，请返回 Codespace并确保存储库和终端已准备就绪。

1. 返回 Codespace。如果已停止，请先重启再继续。
2. 确信星级评分 PR已合并。
3. 如果终端未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd>两次打开 **Issues**选项卡。
7. 按 <kbd>A</kbd>显示全部议题。
8. 使用方向键突出显示标题为 **Allow users to filter games by category and publisher**的议题。
9. 按 <kbd>C</kbd>将议题添加到提示词，并返回 **Session**选项卡。

留意提示词现在以 `#7`（或类似编号）开头。`#`可将 GitHub上的议题或拉取请求（PR）加入上下文。

## 规划筛选功能

规划让你有机会在交给 Copilot之前，确定实现功能或执行任务的方法。对于复杂工作，花一点时间规划始终是好主意。接下来切换到 Plan模式，请 Copilot创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan模式。确认提示词下方的模式指示器显示 **Plan**。
2. 在已添加的议题引用后，输入以下提示词：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot会开始构建计划！它会先探索项目，再确定最佳方法。

3. 过程中，Copilot可能询问筛选功能应如何工作。根据偏好回答；此处没有错误答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动并审查计划。
6. 请 Copilot修改与你的决定不符的计划部分。

## 批准 Autopilot

计划已编写并审查完毕，现在开始实现！使用 Autopilot让 Copilot开展工作。

Autopilot允许 Copilot迭代处理问题，直到它认为任务完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或已安装版本中标注相似的选项。
2. 确信提示词下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot如何根据既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准后可能立即开始实现，因此应先审查计划。如果 Copilot报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为完成。

## 审查并验证实现

代码生成后，应像审查其他代码一样在合并前审查。接下来同时审查代码并运行网站，确保一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive模式。确认模式指示器不再显示 **Plan**或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现和测试。
3. 将结果与议题以及规划期间的决定进行比较。
4. 完成代码审查后，按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查的输出，并请 Copilot解决任何失败项。

## 浏览新功能

代码看起来不错，但能否运行？接下来像之前一样启动应用，并通过 Codespaces转发的端口打开网站。

1. 请 Copilot启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces报告端口 `4321`可用时，选择 **Open in Browser**。
3. 尝试类别筛选、发布者筛选，以及规划中商定的组合筛选。
4. 确信重置和空结果行为符合议题及你的决定。
5. 返回 Codespace，请 Copilot停止已启动的开发服务器。

## 总结与后续步骤

你已使用不同对话模式构建并审查功能。在本课中，你：

- 从 GitHub议题开始了新的 Copilot对话。
- 在 Plan模式中确定了需求。
- 使用 Autopilot模式实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来深入了解代码如何生成，并确保其遵循文档化实践：[使用自定义指令][next-lesson]。

## 资源

- [GitHub Copilot CLI中的 Autopilot][autopilot]
- [Copilot CLI命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
