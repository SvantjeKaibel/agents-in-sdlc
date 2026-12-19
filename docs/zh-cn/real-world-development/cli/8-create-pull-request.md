---
title: "课程 8 - 创建并合并功能 PR"
description: "一起审查筛选、指令、技能更新、QA配置和测试，然后创建 PR并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保证（QA）配置和测试已保存在同一个分支上。现在一起审查这些工作并创建拉取请求。星级评分的拉取请求（PR）由你亲自合并；这次将允许 **Agent Merge**管理流程。

> [!NOTE]
> 通常应将功能、指令更新、技能更新和 QA智能体拆分到几个独立 PR中。为了简化工作坊，你已将完整筛选和质量工作流保存在同一个对话和分支中，全部内容都进入此 PR。

在本课中，你将：

- 了解 Agent Merge以及它如何自动化合并生命周期。
- 检查完整功能更改和验证证据。
- 创建筛选 PR。
- 仅在审查后启用 Agent Merge，并确认 PR已合并。

## 场景

在筛选工作流中，你已使用 Copilot规划、实现和验证功能。Tailspin Toys现在希望自动化剩余 PR工作，同时将合并授权保留在开发者控制下。

## 介绍 Agent Merge

**Agent Merge**会自动完成落地拉取请求所需的剩余工作。启用后，Copilot会处理阻碍 PR的事项，例如修复失败的持续集成（CI）检查、回复审查评论，以及在需要时变基，然后在资源库允许时启用 GitHub自动合并。

截至目前，你一直亲自选择 **Merge pull request**。Agent Merge可以接管这一职责。启用前应审查工作并确认它已准备就绪。

## 使用 Agent Merge管理 PR

所有代码都已创建，现在一起审查、创建 PR，并让 Agent Merge管理流程剩余部分。

1. 返回 Codespace。
2. 输入 `/agent`打开智能体对话框。
3. 从选项列表中选择 **Default**并按 <kbd>Enter</kbd>。
4. 使用命令 `/pr create`创建新 PR。
5. 使用 `/pr agentmerge`激活 Agent Merge。
6. Copilot会在 PR上监控持续集成流程。全部成功后，它会执行合并。
7. 确信能看到 Copilot类似于“PR #14 was squash-merged successfully.”的消息。

> [!IMPORTANT]
> Agent Merge不会绕过必需批准、分支保护、合并队列、资源库设置或权限不足问题。如果被阻止，请阅读报告原因，并在资源库允许时手动完成已审查的合并。

## 总结与后续步骤

你已自动化开发过程的多个环节，包括生成代码、测试和验证代码，以及拉取请求流程。你：

- 了解了 Agent Merge以及它如何自动化合并生命周期。
- 检查了完整功能更改和验证证据。
- 创建了筛选 PR。
- 仅在审查后启用了 Agent Merge，并确认 PR已合并。

接下来，[探索更多实用的 Copilot CLI斜杠命令][next-lesson]，了解上下文、模型、分享和可选云委派。

## 资源

- [使用 Copilot CLI管理拉取请求][manage-prs]
- [Copilot CLI命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
