---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：代理模式 →][next-lesson]

在使用生成式 AI 时，上下文至关重要。如果任务必须按特定方式完成，或 Copilot 应了解某些背景信息，就需要确保这些上下文可供其获取。向 Copilot 共享特定上下文的方法有多种，其中关键方式是[指令文件][instruction-files]，它们可提供有关代码生成的指导。

在本练习中，你将：

- 了解项目特定上下文、编码指南和文档标准如何通过资源库自定义指令和路径限定指令文件传递给 Copilot；
- 在*现有*指令生效的情况下生成用于筛选的第一份数据切片（publishers 辅助函数）；
- 在 `.github/copilot-instructions.md` 中添加新的资源库级标准；
- 重新运行相同提示词，并观察生成的代码采用新标准；
- 将指令更新和筛选切片提交到 `main`，以便 Copilot 在下一练习中使用更新后的指导。

> [!CAUTION]
> 生成的代码可能与部分既定标准有所出入。Copilot具有非确定性。本练习的重点是观察更新指令后行为变化的趋势，而不是要求输出逐字符匹配。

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

## 创建用于更改的分支

接下来按照最佳实践为更改创建分支。

1. 从上一练习返回 codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始全新对话。模式和模型选择因练习而异；关键步骤会在相应位置说明。

要了解自定义指令的影响，请先在现有指令文件生效时发送提示词。稍后更新指令并重新发送相同提示词，以观察差异。

1. 关闭上一练习中打开的编辑器标签页，让 Copilot只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应位于何处。
3. 在聊天视图的智能体下拉列表中选择 **Agent**，以便 Copilot 应用文件更改。

   ![截图显示聊天视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常涉及辅助函数文件及其测试。
6. 留意建议的辅助函数是一个类型化函数，它以 `db` 客户端作为第一个参数，并返回类型化的发布者数组；这是来自 `.github/instructions/drizzle.instructions.md` 中的数据层约定（适用于 `src/lib/*.ts`）。
7. 留意建议的代码**缺少** TSDoc 文档注释和文件级注释标题。

> [!CAUTION]
> 由于 Copilot具有概率性，即使没有指示，它也可能添加文档注释。如果发生这种情况也无妨；更新指令后的一致性改善仍是本练习的重点。

## 添加新的资源库标准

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

## 重新运行提示词并观察变化

1. 返回 Copilot Chat并选择 **New Chat** 清空上下文。
2. 再次进入 `src/lib/publishers.ts`，让 Copilot 聚焦正确文件。
3. 发送与之前相同的提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 留意建议的文件现在以类似以下的注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 留意建议的函数现在包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你刚刚引导 Copilot遵循新的项目标准，并将它应用到下一练习所依赖的实际代码中。

## 提交指令并推送分支

指令文件与资源库中的其他资产一样，应通过与其他项目条目相同的源代码管理方式进行管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端窗口。
2. 在终端中运行以下命令，确认指令更新和辅助函数更改已存在：

   ```bash
   git status
   ```

3. 在终端中暂存并提交指令更新以及 Copilot 为辅助函数基础所更改的全部文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 在终端中将分支推送到资源库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支已推送后，应创建拉取请求并将其关联到待办事项中的文档标准议题。虽然可以手动完成，但 Copilot 可通过项目中已连接的 GitHub 工具代为执行。提示 Copilot 查找议题、创建 PR，并在关闭议题后合并。

> [!NOTE]
> 本练习是 Copilot 首次代你操作 GitHub。项目模板已将 GitHub 工具连接到工作区，无需额外设置；Copilot 首次使用工具时，VS Code可能提示登录 GitHub。按照提示允许访问即可。稍后的练习会介绍此连接（模型上下文协议）的工作方式。

1. 在 codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat视图，并在智能体选择器中确保已选择 **Agent**。
3. 请 Copilot 查找与更新指令文件相关的议题，并根据当前分支创建 PR，说明指令更新及为即将进行的筛选工作添加的 publishers 辅助函数基础：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会开始查找议题并创建 PR。
5. 当系统提示 **Allow** Copilot 代你执行 GitHub 操作时，请审查命令并在合适时选择 **Allow**。
6. PR 创建后，请 Copilot 合并 PR，并使用以下提示词将分支返回到 main：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 当系统提示 **Allow** Copilot 代你执行 GitHub 操作和运行 shell命令时，请审查命令并在合适时选择 **Allow**。

至此，你已在 GitHub Copilot 的帮助下创建并合并了拉取请求！

## 总结与后续步骤

你已了解 Copilot 如何通过此项目的指令文件获取上下文，随后在 VS Code 中使用 Copilot Chat：

- 发送代码生成提示词，并观察在*现有*指令下 Copilot 会生成什么；
- 在 `.github/copilot-instructions.md` 中添加新的资源库级标准；
- 重新运行相同提示词，并观察建议的代码采用新标准；
- 将指令更新和辅助函数基础提交到 `main`，供下一练习使用。

接下来，[在代理模式中][next-lesson]运用这些指令，让 Copilot 在代码库中添加新功能。

## 资源

- [用于 GitHub Copilot 自定义的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 的个人自定义指令][personal-instructions]
- [Awesome Copilot - 指令文件及其他资源][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
