---
title: "课程 9 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、分享会话和可选云委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

像所有优秀的 CLI工具一样，GitHub Copilot CLI包含许多用于交互的斜杠命令。这些命令提供高级功能、幕后信息和更多配置选项。你已使用过 `/diff`、`/mcp`、`/skills`、`/agent`和 `/pr`等命令。接下来探索其中几项。

在本课中，你将：

- 使用 `/context`和 `/compact`了解 Copilot如何管理对话上下文。
- 使用 `/model`探索可用模型。
- 了解 `/share`如何导出或分享会话。
- 探索用于并行工作、工作树和委派给云智能体的可选命令。

## 场景

核心 CLI工作流已完成。现在看一些附加能力：管理上下文、切换模型、分享会话，以及可选地委派任务给[Copilot云智能体][about-cloud-agent]。

## 探索 Copilot CLI上下文

处理更大或更复杂的任务时，可能会触及模型的最大上下文窗口。Copilot CLI会在需要时自动压缩对话，也可使用斜杠命令自行检查或压缩。

1. 返回 Codespace，如果尚未打开，则从资源库根目录启动 Copilot CLI。
2. 输入：

   ```plaintext
   /context
   ```

3. 留意模型、当前 token用量，以及上下文如何划分为系统指令、工具、消息和剩余空间。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context`并比较结果。如果对话本来较小，变化可能不明显。

> [!NOTE]
> 随着上下文窗口被填满，Copilot CLI会自动压缩上下文。如果希望自行选择压缩时机，可使用 `/compact`。切换到不相关任务并希望全新对话时，可使用 `/clear`或 `/new`。

## 选择模型

不同模型具有不同优势，开发者偏好也各异。Copilot CLI允许列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及用量信息。
3. 保持当前模型、选择其他模型，或按 <kbd>Esc</kbd>关闭列表。

## 分享会话

团队协作和分享学习成果有助于每个人提高 AI工具使用能力。`/share`命令可以将会话导出为 Markdown或 HTML文件、创建可分享链接或发布 GitHub gist。

1. 输入 `/help`并查看已安装版本中的 `/share`选项。
2. 如果希望分享此会话，请选择适合需求的目标，例如使用 `/share file`导出本地 Markdown文件。
3. 将会话导出内容发送给他人或发布前先审查。会话导出可能包含提示词、响应和项目详情。

发布链接或 gist为可选操作。不要发布团队不打算共享的资源库或对话内容。

## 可选：横向扩展或委派

核心工作坊已完成。Copilot CLI还提供用于处理大型任务的命令：

- `/fleet`可将独立子任务分配给多个子智能体并行运行。
- `/worktree`可为单独任务创建隔离的 Git工作树。
- `/delegate`可将任务发送给 Copilot云智能体，使其异步工作并可能创建拉取请求。

这些命令为可选操作，因为它们可能创建额外工作树或远程工作。尝试前请先启动一个全新且范围明确的任务，并通过正常工作流审查结果。如果希望深入了解异步智能体工作，可继续学习[云智能体工作坊][cloud-workshop]。

## 总结与后续步骤

使用 Copilot CLI中的斜杠命令，可配置工具、分享会话并了解幕后情况。在本课中，你：

- 使用 `/context`和 `/compact`了解了 Copilot如何管理对话上下文。
- 使用 `/model`探索了可用模型。
- 了解了 `/share`如何导出或分享会话。
- 探索了用于并行工作、工作树和委派给云智能体的可选命令。

还有更多斜杠命令可探索！接下来通过[回顾所学内容][next-lesson]和后续学习建议结束本课程。

## 资源

- [Copilot CLI命令参考][cli-reference]
- [Copilot CLI中的上下文管理][context-management]
- [关于 Copilot云智能体][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
