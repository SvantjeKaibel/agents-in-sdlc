---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は、Copilot CLI を基盤とするデスクトップアプリケーションです。エージェント主導の開発を単一の集中ワークスペースへ取り込みます。並列エージェント セッション、切り替え可能なセッション モード、共有キャンバス、ネイティブな GitHub Issue 管理とプルリクエスト管理に加え、rebase、レビュー フィードバック、継続的インテグレーション (CI) 修正、マージまでプルリクエストを進める **Agent Merge** を備えています。

ワークショップでは、1つの連続した Tailspin Toys ワークフローに取り組みます。

1. プロジェクトを準備し、app をインストールし、リポジトリを接続し、ワークスペースと用意されたバックログを確認します。
2. 星評価へ対象を絞った変更を行い、ブラウザーでレビューし、最初のプルリクエスト (PR) を手動でマージします。
3. フィルター Issue から開始し、**Plan** モードでアプローチを定義し、**Autopilot** モードで構築し、**Interactive** モードでレビューします。
4. リポジトリ指示を更新し、フィルター作業へ適用します。
5. 既存の `quality-checks` スキルをカスタマイズし、プロジェクトのチェックへ使用します。
6. Playwright Model Context Protocol (MCP) server を追加し、ブラウザーでフィルターを確認します。
7. 品質保証 (QA) カスタムエージェントを作成し、要件、カバレッジ、検証証拠をレビューします。
8. フィルター変更全体をレビューし、2つ目の PRへ Agent Merge を使用します。
9. Canvas が利用可能か確認し、Database Explorer を使い、リポジトリ保存のトリアージ Canvas を作成してテストします。必要な機能が利用できない場合はブロッカーを記録し、読み取り専用の代替手段を使うか、まとめへ進みます。

ワークショップの焦点を保つため、星評価と、指示更新、スキル更新、QA プロファイル、テストを含むフィルター機能という 2つの PRを作成します。更新済みの `main` からそれぞれ開始します。フィルターと品質のワークフローは、各ツールを確認しながら作業を積み重ねられるよう、1つのセッション、worktree、ブランチを共有します。最後の Canvas 演習は同じセッションに保持し、PRワークフローを繰り返すのではなく共有サーフェスの作成とテストへ集中します。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトのコピーを作成します |
| [1. Copilot app のインストール][ex1] | セットアップ | app をインストールし、プロジェクトへ接続し、ワークスペースを確認します |
| [2. 星評価を追加する: 最初の小さな改善][ex2] | 最初の変更 | 既存の評価と null の代替表示を追加し、PR 1をマージします |
| [3. エージェントモード: Plan と Autopilot][ex3] | エージェントモード | Issue から機能を計画し、Autopilotで構築し、Interactive モードでレビューします |
| [4. カスタム指示で Copilotを誘導する][ex4] | コンテキスト | 指示を確認して更新し、フィルターへ適用します |
| [5. quality-checks スキルをカスタマイズして使用する][ex5] | 繰り返し実行できるチェック | 既存スキルを確認し、レポート形式を変更して実行します |
| [6. Playwright MCPで機能を検証する][ex6] | ブラウザー観察 | Customize から MCP を設定し、フィルターの動作を確認します |
| [7. QA エージェントを作成して使用する][ex7] | 要件とカバレッジ | 専門プロファイルを作成して選択し、最終検証証拠を収集します |
| [8. 機能 PRを作成してマージする][ex8] | レビューとマージ | フィルター、指示、スキル、QA プロファイル、テストをレビューし、2つ目の PRへ Agent Merge を使用します |
| [9. キャンバスを確認して作成する][ex9] | コラボレーション | Database Explorer を使い、リポジトリ保存のトリアージ Canvas を作成してテストします |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、成果物、追加リソースを確認します |

## 前提条件

このワークショップへ参加する前に、次を準備してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、または Enterprise** プランを含む GitHub アカウント
- [ ] **macOS、Linux、または Windows** を実行するコンピューター
- [ ] コンピューターに[インストールされた Git][install-git]

> [!TIP]
> 有料プランをお持ちでない場合、認定学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI 機能が含まれます。

> [!NOTE]
> Copilot app は Codespace ではなく開発者自身のコンピューターで実行されるため、[前提条件演習][ex0]で app をインストールする前に Node.js をインストールし、プロジェクトのコピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合、管理者が **GitHub Copilot app** ポリシーを有効にする必要があります。これは Copilot CLI ポリシーとは別です。

## 始める

**[前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students