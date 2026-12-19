---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI のモード、カスタマイズ、MCPツール、プルリクエスト自動化を学びながら、Tailspin Toys の 2つの変更を作成、検証、提供します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** を使うと、ターミナルからエージェント型コーディング アシスタントとして GitHub Copilot を利用できます。コードベースを調査し、コードを生成し、コマンドを実行し、外部ツールへ接続します。すべてコマンド ラインから行えるため、グラフィカルエディターへ切り替えずに作業を続けられます。

ワークショップでは、1つの連続した Tailspin Toys ワークフローに取り組みます。

1. GitHub Codespaces でプロジェクトを準備し、Copilot CLI をインストールし、操作方法を確認します。
2. 星評価に的を絞った変更を行い、ブラウザーでレビューし、最初のプルリクエスト (PR) を手動でマージします。
3. フィルター Issue から開始し、Plan モードでアプローチを定義し、Autopilot モードで構築し、Interactive モードでレビューします。
4. リポジトリ指示を更新し、フィルター作業へ適用します。
5. 既存の `quality-checks` スキルをカスタマイズし、プロジェクトのチェックへ使用します。
6. Playwright Model Context Protocol (MCP) server を追加し、ブラウザーでフィルターを確認します。
7. 品質保証 (QA) カスタムエージェントを作成し、要件、カバレッジ、検証証拠をレビューします。
8. フィルター変更全体をレビューし、フィルター PRへ Agent Merge を使用します。
9. コンテキスト、モデル、共有、オプションのクラウド委任に関するスラッシュコマンドを確認します。

ワークショップの焦点を保つため、星評価と、指示更新、スキル更新、QA プロファイル、テストを含むフィルター機能という 2つの PRを作成します。フィルターと品質のワークフローは、各ツールを確認しながら作業を積み重ねられるよう、1つの会話とブランチを共有します。

## レッスン

| レッスン | トピック | 説明 |
| ------ | ----- | ----------- |
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証し、操作方法を確認します |
| [2. 星評価を追加する: 最初の小さな改善][ex2] | 最初の変更 | 既存の評価と null の代替表示を追加し、最初の PRをマージします |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェントモード | Issue から機能を計画し、Autopilotで構築し、Interactive モードでレビューします |
| [4. カスタム指示で Copilotを誘導する][ex4] | コンテキスト | 指示を確認して更新し、フィルターへ適用します |
| [5. quality-checks スキルをカスタマイズして使用する][ex5] | 繰り返し実行できるチェック | 既存スキルを確認し、レポート形式を変更して実行します |
| [6. Playwright MCPで機能を検証する][ex6] | ブラウザー観察 | CLIへ MCP を設定し、フィルターの動作を確認します |
| [7. QA エージェントを作成して使用する][ex7] | 要件とカバレッジ | 専門プロファイルを作成して選択し、最終検証証拠を収集します |
| [8. 機能 PRを作成してマージする][ex8] | レビューとマージ | 変更全体をレビューし、PRを作成し、Agent Merge を使用します |
| [9. GitHub Copilot CLI のスラッシュコマンド][ex9] | CLI 機能 | コンテキスト、モデル、共有、cloud agentへの任意の委任を確認します |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、再利用可能なカスタマイズ、追加リソースを確認します |
| [任意: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログベースのエージェントをデプロイして Web サイトへ接続します |

## 前提条件

このワークショップへ参加する前に、次を準備してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、または Enterprise** プランを含む GitHub アカウント
- [ ] リポジトリと Codespace を作成できる権限
- [ ] ターミナルまたはコマンド ライン操作の基本的な知識

> [!TIP]
> 有料プランをお持ちでない場合、認定学生は [GitHub Education][student-plan] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI 機能が含まれます。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## 始める

**[前提条件から始める →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
