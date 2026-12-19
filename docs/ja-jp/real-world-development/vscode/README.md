---
slug: ja-jp/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[VS Code の GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** を使うと、普段使用しているコードエディターへ GitHub Copilot を取り込めます。Visual Studio Code（および GitHub Codespaces）で Copilot Chat の agent modeを操作し、MCP経由で外部ツールへ接続し、カスタムエージェントを活用できます。IDE を離れずに作業でき、Copilot はファイル、ターミナル、問題の状況を把握できます。

まずカスタム指示を追加し、Copilot が指示に従う様子を確認します。続いて agent mode を使い、UI、データレイヤー、テストにまたがるフィルター機能を構築します。次に Playwright MCP server を接続し、プルリクエストを作成する前に Copilot にブラウザー操作で機能をテストさせます。最後にアクセシビリティ作業用のカスタムエージェントをレビューして使用し、エディターを離れずに Copilot の変更を監視、誘導、反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム指示][ex1] | コンテキスト | VS Codeでカスタム指示を追加して検証します |
| [2. Agent Mode][ex2] | コード生成 | agent modeでフィルター機能を構築します |
| [3. Playwright による MCP][ex3] | 外部ツール | Playwright MCP serverを使ってブラウザーで機能をテストします |
| [4. カスタムエージェント][ex4] | 専門エージェント | カスタムエージェントを確認して使用します |
| [5. エージェントの管理][ex5] | 監視 | エージェント セッションを監視して誘導します |
| [6. 反復改善][ex6] | レビュー | Copilot の作業をローカルでレビューし、次のステップを選びます |
| [任意: Foundry を組み込む][foundry-toolkit] | AI エージェント | VS Codeと Foundry Toolkit を使う 3つのモジュールで、モデルを準備し、エージェントをデプロイしてサイトへ接続します |

## 前提条件

このワークショップへ参加する前に、次を準備してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、または Enterprise** プランを含む GitHub アカウント
- [ ] GitHub Codespaces へのアクセス

> [!TIP]
> 有料プランをお持ちでない場合、認定学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI 機能が含まれます。

[callout-student-plan-education]: https://github.com/education/students
## 始める

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
