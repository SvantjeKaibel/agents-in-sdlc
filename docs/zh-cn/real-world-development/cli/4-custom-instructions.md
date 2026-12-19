---
title: "课程 4 - 使用自定义指令引导 Copilot"
description: "探索资源库指令，添加文档标准，并将其应用到筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

在使用生成式 AI时，上下文至关重要。如果任务必须按特定方式完成，应让 Copilot能够获取这些指导。[指令文件][instruction-files]不仅描述希望生成的代码，还说明代码应如何构建。现在筛选功能已构建，接下来探索 Copilot使用的指令、添加文档标准，并将其应用到代码。

在本课中，你将：

- 了解资源库指令和路径限定指令文件如何传递给智能体。
- 更新指令文件以确保遵循编码标准。
- 查看指令文件对代码的影响。

## 场景

与优秀的开发团队一样，Tailspin Toys 为开发实践制定了一套指南和要求，包括：

- 注释应解释意图和非显而易见的决定，而不是重复代码。
- `db/` 和 `src/lib/`中的导出函数应使用 TSDoc/JSDoc说明用途、参数和返回值，并在存在时包含可注入的 `db`参数。
- 可复用 Astro组件应记录其 `Props`约定，并在相关代码变化时同步更新注释。
- 保留现有格式和 lint指导。

通过指令文件，可确保 Copilot获得所需信息，按照突出显示的实践完成任务。

## 指令文件

自定义指令可用于向 Copilot提供上下文和偏好，使其更好地理解你的编码风格和需求。借助此功能，可以引导 Copilot给出更相关的建议和代码片段。可以指定首选编码规范、库，甚至希望包含的注释类型。可以为整个资源库创建指令，也可以为特定任务上下文创建文件类型指令。

指令文件分为两类：

- `.github/copilot-instructions.md`：单个指令文件，会用于资源库的**所有** Copilot请求。该文件应包含与大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导。

> [!NOTE]
> 其他指令格式及支持情况因环境而异。在依赖特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 探索此项目中的自定义指令文件

为帮助开始，初始项目中已包含一组指令文件。在修改前先探索现有内容，以便观察影响。

1. 返回 Codespace。
2. 在 Codespaces编辑器中（不在终端）打开 `.github/copilot-instructions.md`。
3. 浏览该文件，留意简短的项目说明及编码指导。这些指令适用于本资源库中所有与 Copilot的交互。
4. 打开 `.github/instructions`文件夹并浏览其中文件。留意其中包含用于 Astro文件、Drizzle数据层、测试等的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo`字段：它设置确定指令适用哪些文件的 glob。
6. 打开 `.github/instructions/drizzle.instructions.md`并留意其指向其他指令文件和现有项目文件的链接。这样可以将大型指令集拆分为较小的可复用文件，并指引 Copilot参照示例。

## 更新指令文件以匹配团队指导

现有文件是良好开端，但仍有缺口。现在修改核心 `copilot-instructions.md`文件，确保新生成的 TypeScript包含 TSDoc注释。

1. 在 `.github/copilot-instructions.md`中找到标题为 **Code formatting guidance**的章节，通常位于第 35 行附近。
2. 将以下内容作为最后一个项目符号添加：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指导

Copilot CLI会在对话开始时加载资源库指令。保存更新后的指令后，退出并恢复筛选对话，以便 Copilot在不丢失功能上下文的情况下采用新指导。

1. 如果筛选对话仍处于打开状态，输入 `/exit`关闭它。Copilot CLI会自动保存对话。
2. 在 `game-filters-cli`分支的资源库根目录恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话并确认已检出 `game-filters-cli`分支。
3. 请 Copilot应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并阅读已更改的 TypeScript文件。留意新生成的 TSDoc注释，并确认其准确说明代码。

## 总结与后续步骤

你已了解 Copilot CLI如何通过指令文件获取上下文，并将新标准应用到功能中。具体而言，你：

- 了解了资源库指令和路径限定指令文件如何传递给智能体。
- 更新了指令文件以确保遵循编码标准。
- 看到了指令文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks技能][next-lesson]，确保持续运行 lint 和测试。

## 资源

- [为 Copilot CLI添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot - 指令文件及其他资源][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
