---
title: "练习 12 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot app 配置 Pages 工作流，审查其拉取请求，并验证已上线的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages 部署，为 Space Quiz 提供一个公开访问地址。Copilot 可以准备工作流并指导部署，但你仍需负责审查更改并确认网站已上线。

在本课中，你将：

- 请 Copilot 配置 GitHub Pages 部署。
- 合并前审查工作流和拉取请求。
- 跟踪部署并验证已发布的网站。

## 场景

Space Quiz 已位于 GitHub 资源库中，但用户仍需要一种简单的方式来试用它。通过 GitHub Pages 发布这个单文件网站，可以从公共 URL 访问，无需添加服务器或运行时依赖项。

## 请 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。发送此提示词前，请审查批准设置和目标资源库。如果设置为**全部批准**，可能不会再收到单独的确认提示。

在 `space-quiz` 的 Copilot app 会话中，发送以下提示词：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审查工作流和拉取请求

1. 确认只有在资源库尚不存在 README 时才会添加 README。
2. 审查拉取请求中的更改，包括工作流的构建和部署步骤、触发器及权限。
3. 确认工作流从默认分支部署，而不是从未合并的拉取请求部署。
4. 请求必要的更正并审查更新后的差异。授权合并前，请等待所需拉取请求检查通过。

## 授权合并和部署

> [!WARNING]
> 以下提示词授权智能体合并已审查的拉取请求、更改资源库的 Pages 设置并发布网站。只在完成审查、确认资源库和拉取请求无误后发送。

将 `<PR_NUMBER>` 替换为你审查过的拉取请求编号，然后发送以下提示词：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段示意图：已合并的 space-quiz 拉取请求；成功运行的 GitHub Actions Deploy website，其中包含 Build website、Upload artifact 和 Deploy to Pages 步骤；以及位于 yourname.github.io/space-quiz/ 的已上线 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟踪 GitHub Actions 部署运行，直到其成功完成。
2. 打开报告中的 URL，并确认能正常加载 Space Quiz。

如果智能体无法启用 Pages 或合并拉取请求，请按照其提供的具体说明操作。部署成功且实时网站可正常加载后，才应视为任务完成。

## 总结与后续步骤

你的 Space Quiz现已发布为可访问的实时网站，并且你已验证部署，而不是只依赖智能体的报告。继续学习[练习 13：审查与后续步骤][next-lesson]。

[next-lesson]: ../13-review/
