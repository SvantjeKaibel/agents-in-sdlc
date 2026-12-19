---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要准备好所需环境。你将创建 Tailspin Toys 资源库的副本，启动一个用于工作的 [codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 已正常运行。

## 设置实验资源库

要为将要编写的代码创建资源库副本，请根据[模板][template-repository]创建一个实例。新实例将包含实验所需的全部文件，你将在完成练习时使用它。

1. 在新的浏览器窗口中，导航到 [Tailspin Toys 模板][tailspin-template]。
2. 在实验资源库页面中选择 **Use this template** 按钮，创建资源库副本，然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果你正在参加由 GitHub 或 Microsoft 主办的研讨会，请按照导师提供的说明操作。否则，请在可使用 GitHub Copilot 的组织中创建新资源库。

    ![输入资源库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下所创建的资源库路径（**organization-or-user-name/repository-name**），稍后实验中会用到。

> [!NOTE]
> **待办事项已准备好**
>
> 通过模板创建资源库时，会自动创建一份 GitHub 议题待办事项。整个工作坊都会围绕这些议题开展，无需自行创建。

## 创建 codespace

接下来，使用 codespace 完成实验练习。

[GitHub Codespaces][codespaces] 是一种云端开发环境，可直接在浏览器中编写、运行和调试代码。它提供功能完整的 IDE，并支持多种编程语言、扩展和工具。

1. 导航到新建的资源库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 选项卡，然后选择 **+** 按钮创建新的 Codespace。

    ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

Codespace 的创建可能需要几分钟，不过这仍远快于手动安装全部服务！在等待期间，可以先探索 GitHub Copilot 的其他功能，下一步会介绍它们。

> [!CAUTION]
> 后续练习会再次使用此 codespace。暂时请在浏览器标签页中保持它处于打开状态。

> [!NOTE]
> 本工作坊可在 codespace 或本地 [dev container][dev-containers] 中运行。两者都能确保环境预装了顺畅完成工作所需的全部先决条件。如果希望在本地运行，请打开克隆后的资源库，在提示时选择 **Reopen in Container**；VS Code 会构建与 codespace 相同的 dev container。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 使用 GitHub Copilot Chat 和代理模式

要访问 GitHub Copilot Chat 代理模式，IDE 中需要安装 GitHub Copilot Chat 扩展；使用 GitHub Codespace 时通常已预装。

> [!TIP]
> 如果尚未安装 GitHub Copilot Chat 扩展，可[从 Visual Studio Code Marketplace 安装][copilot-chat-extension]；也可以在 Visual Studio Code 中打开扩展视图，搜索 **GitHub Copilot Chat**，然后选择 **Install**。

安装扩展后，可能需要使用 GitHub 账户进行身份验证才能启用。

1. 返回 codespace。
2. 如果编辑器右侧看不到 Copilot Chat，请选择 codespace 顶部的 **Copilot Chat** 图标。
3. 在 Copilot Chat 窗口中输入类似 "Hello world" 的消息，然后按 Enter。此操作会激活 Copilot Chat。
4. 如果尚未完成身份验证，系统会提示登录 GitHub 账户。按照说明完成身份验证。

    ![Copilot Chat 身份验证提示示例](../../../_images/ex1-copilot-authentication.png)

5. 身份验证后，应能看到 Copilot Chat 窗口。

## 总结

恭喜，你已创建实验资源库副本！现在也已开始创建 codespace，后续可在其中编写代码。

## 下一步

接下来让 Copilot 开始工作。继续学习[练习 1 - 自定义指令][next-lesson]，向 Copilot 传授项目约定。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [通过模板创建资源库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
