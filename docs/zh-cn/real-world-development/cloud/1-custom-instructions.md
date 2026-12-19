---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

在使用生成式 AI 时，上下文至关重要。如果任务必须按特定方式完成，或 Copilot 应了解某些背景信息，就需要确保这些上下文可供其获取。[指令文件][instruction-files]正是用于提供此类指导，让 Copilot 不仅理解你想做什么，还理解你希望如何完成。

在本练习中，你将：

- 了解项目特定上下文、编码指南和文档标准如何通过资源库自定义指令和路径限定指令文件传递给 Copilot；
- 在 `.github/copilot-instructions.md` 中添加一条新的资源库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 学习路径不同，本练习不会运行提示词前后对比；Copilot 云智能体在 GitHub 议题上异步工作，因此很难在实时对比中展示效果。稍后审查云智能体创建的拉取请求时，会看到指令文件产生的影响。

## 指令文件

### 场景

与优秀的开发团队一样，Tailspin Toys 为开发实践制定了一套指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应通过 TSDoc 文档注释将文档添加到代码中。
- 应在每个文件开头添加注释块，说明该文件的用途。

通过指令文件，可以确保 Copilot 获得所需信息，按照突出显示的实践完成任务。

### 自定义指令

自定义指令可用于向 Copilot 提供上下文和偏好，使其更好地理解你的编码风格和需求。借助此功能，可以引导 Copilot 给出更相关的建议和代码片段。你可以指定首选编码规范、库，甚至希望包含的注释类型。可以为整个资源库创建指令，也可以为特定任务上下文创建文件类型指令。

指令文件分为两类：

- `.github/copilot-instructions.md`：单个指令文件，会用于资源库的**所有** Copilot 请求。该文件应包含项目级信息，例如通常发送给 Copilot 的聊天或 CLI 请求都需要了解的上下文。可包括所用技术栈、正在构建的内容概述、最佳实践和其他全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建。可用于为特定语言（如 TypeScript 或 Astro）或创建 UI 组件、新单元测试集等任务提供指南。

> [!NOTE]
> 在 IDE 中工作时，指令文件仅用于 Copilot Chat 的代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用资源库级指令和带 `applyTo` 前置元数据的 `*.instructions.md` 文件。
>
> 最后，Copilot [支持使用其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

全面讨论如何创建指令文件超出了本工作坊的范围。不过，示例项目中的示例体现了一种代表性方法。总体而言：

- 将 `copilot-instructions.md` 中的指令聚焦于项目级指导，例如正在构建的内容说明、项目结构和全局编码标准。
- 使用 `*.instructions.md` 文件为文件类型（单元测试、Astro 组件、数据层）或特定任务提供明确指令。
- 使用自然语言。确保指导清晰，并说明代码应该及不应该呈现的示例。

与使用 AI 的方式一样，创建指令文件没有唯一正确的方法；通过试验可找到最适合项目的方案。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应维护完善的指令文件集合。探索本项目中的指令时，可能会注意到存在用于多种任务的文件，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成指令文件。各界面呈现方式略有不同（例如，在 VS Code 中选择 **Configure Chat → Generate Agent Instructions**，或在 Copilot CLI 中运行 `/init`）；相关课程会在适用位置说明。
>
> 正在寻找模板或起点？可以探索 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索此项目中的自定义指令文件

花点时间阅读资源库附带的指令文件：其中包含一个核心 `copilot-instructions.md` 和多个用于各种任务的 `*.instructions.md` 文件。请在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，留意简短的项目说明以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等章节。在 **Code standards** 下，留意嵌套的 **GitHub Actions Workflows** 指导；它适用于你与 Copilot 的任何交互。
3. 打开 `.github/instructions` 文件夹并浏览。注意其中包含用于 Astro 文件、Drizzle 数据层、测试等的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段：它设置一个 glob（相对于资源库根目录），用于确定哪些文件适用这些指令。此处，任何 TypeScript 测试文件（例如匹配 `**/*.test.ts` 的文件）都会匹配。
5. 留意用于创建此项目单元测试的具体指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。留意其中指向其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将大型指令集拆分为较小的可复用文件，并指引 Copilot参照示例生成代码。（其中的路径相对于指令文件，而不是资源库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目的编码标准，但尚未要求代码内文档。在后续步骤中，你会添加 TSDoc 文档注释和文件注释标题的规则。

## 添加新的资源库标准

下一步是本练习中唯一需要编辑的内容：添加一条项目级规则，要求文档以 TSDoc 文档注释和文件级注释标题的形式保留在代码中。云智能体将在稍后处理分配给它的议题时读取这条规则。

编辑前，请先设置一个分支（云智能体会读取议题目标分支上的指令，但仍应整洁地提交所做的编辑）：

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。接下来确保仓库编码标准已记录在案，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，它通常位于第 27 行附近。留意该部分如何记录项目编码标准，但尚未规定代码内文档，这正是生成的辅助代码没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 行，指示 Copilot 添加文件注释标题和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 与上一课一样，指令文件可以在资源库级别（`.github/copilot-instructions.md`）创建全局指导，也可以通过 `*.instructions.md` 文件为特定语言、文件类型或任务提供指令。对于刚添加的文档注释规则，资源库级文件是合适的存放位置。

## 提交、推送并合并指令更新

云智能体会从议题所指向的分支读取指令文件。在下一个练习中分配议题时，Copilot 将从 `main` 创建分支，因此指令更改必须进入 `main`，云智能体才能读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。随后，云智能体将在处理下一练习中分配的议题时读取这些指令。

> [!TIP]
> 如果希望在本工作坊中直接使用 `main`，可以跳过分支，直接向 `main` 提交并提交。保留分支步骤是为了让工作坊贴近真实项目中的处理方式。

## 总结与后续步骤

你已了解 Copilot 如何通过指令文件获取上下文，并向 `.github/copilot-instructions.md` 添加了新的资源库级标准。稍后审查云智能体生成的拉取请求时，可以观察这条标准的实际效果。

接下来，[将第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [用于 GitHub Copilot 自定义的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot - 指令文件、自定义智能体和更多资源][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
