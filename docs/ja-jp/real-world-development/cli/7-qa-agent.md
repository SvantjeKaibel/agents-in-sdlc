---
title: "レッスン 7 - QA エージェントを作成して使用する"
description: "Issue 要件、quality-checks スキル、Playwright MCP を組み合わせる QA カスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルで自動チェックを実行し、Playwright MCPでブラウザー上のフィルター操作を確認しました。次は、これらの機能を明確に定義された QA プロセスを持つカスタムエージェントへ統合します。

このレッスンでは、次のことを行います。

- カスタムエージェントが指示ファイル、スキル、MCPツールと連携する仕組みを確認します。
- 再利用可能な品質保証プロファイルを作成して確認します。
- QA エージェントを選択し、フィルター Issue と照合して結果をレビューします。

## シナリオ

Tailspin Toysでは、プルリクエスト (PR) を作成する前に、要件、コード品質、自動チェック、テストカバレッジ、ブラウザー動作を一貫してレビューします。カスタムエージェントはその QA プロセスを調整し、再利用可能なレポートを提供できます。

## カスタムエージェントとは

カスタムエージェントは、Markdown プロファイルで定義する Copilot の専門的な役割です。プロファイルには目的、指示、利用可能なツールを記載します。このワークショップでは、`.github/agents/qa.agent.md` に QA 役割を定義し、Copilot CLI で選択します。

ここまで使用したカスタマイズは役割が異なります。リポジトリ指示はチームの標準を示し、`quality-checks` スキルは繰り返し実行するチェックをまとめ、Playwright MCPはブラウザーツールを提供し、QA プロファイルはこれらを要件評価とレポート作成に使う方法を Copilotへ伝えます。カスタマイズを置き換えるものではなく、新しい会話を開始する必要もありません。

## QA プロファイルを作成する

機能 PR を作成する前に、再利用可能な QA プロファイルを作成します。プロファイルには QA のチェック項目と遵守すべき境界を定義します。

1. Codespace に戻り、フィルター会話が Interactive モードであることを確認します。
2. デフォルトエージェントに新しいカスタムエージェントの作成を依頼します。

   ```plaintext
   `.github/agents/qa.agent.md` に QA という名前のカスタムエージェントを作成してください。機能を Issue と合意済み要件に照らして確認し、リポジトリの指示に従い、`quality-checks` skill を実行し、Playwright MCP を使って動作を検証し、カバレッジが不足している場合はテストを追加します。

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使用する前に、プロファイルをレビューし、想定する QA ワークフローと境界が反映されていることを確認します。これにより、機能を検証するだけのエージェントが、不完全または過度に広い権限で実装を変更することを防ぎます。

1. `/diff` を実行し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須で、`name` は省略できますが、指定するとエージェントに分かりやすい表示名を付けられます。
3. プロファイルの指示を読み、QA が要件から開始し、リポジトリ指示に従い、`quality-checks` スキルを実行し、Playwright MCPを使用することを確認します。
4. QA が裏付けとなる証拠をレポートし、実装コードの変更前に確認し、コミットやプルリクエストを作成しないことを確認します。
5. プロファイルに責務や境界が不足している場合は、続行前にデフォルトエージェントへ修正を依頼します。

## Issue に対して QA を実行する

プロジェクトエージェントは会話の開始時に読み込まれます。プロファイル作成後に同じフィルター会話を再開し、QA を選択して、Issue と計画判断をコンテキストに使えるようにします。

1. 次のプロンプトでエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりのため、利用可能なエージェント一覧に表示されない場合があります。ただしエージェントは存在するため、上記のコマンドで有効化できます。

2. 次のプロンプトで、QA エージェントに機能のレビューを依頼します。

   ```plaintext
   Issue と計画で決定した内容に照らしてフィルター機能をレビューしてください。PR の対象として準備できていますか。
   ```

3. QA エージェントが作業を開始します。
4. 完了後に提示されたレポートを確認します。

## まとめと次のステップ

ワークフローへ再利用可能な専門ロールを追加し、その作業をレビューしました。このレッスンでは次のことを行いました。

- カスタムエージェントが指示ファイル、スキル、MCPツールと連携する仕組みを確認しました。
- 再利用可能な品質保証プロファイルを作成して確認しました。
- QA エージェントを選択し、フィルター Issue との照合結果をレビューしました。

実装、スキル更新、QA プロファイル、テスト、検証レポートがレビュー準備完了です。次は、[機能 PRへまとめて Agent Merge を使用][next-lesson]します。

## リソース

- [Copilot CLI 用のカスタムエージェントを作成する][create-agents]
- [カスタムエージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
