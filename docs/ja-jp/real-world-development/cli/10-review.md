---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI ワークフロー、2つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

継続的な Tailspin Toys ワークフローで GitHub Copilot CLI を使用しました。具体的には次のことを行いました。

- Codespace の準備、Copilot CLI のインストール、プロジェクトの確認、フィルター Issue の特定を行いました。
- 星評価を追加し、転送ブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルター Issue から開始し、Plan モードでアプローチを定義し、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム指示でエージェントを誘導し、既存の `quality-checks` スキルをカスタマイズして単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) server を追加し、実際のブラウザーでフィルターを確認しました。
- 要件、カバレッジ、スキル結果、ブラウザー上の証拠を評価する品質保証 (QA) カスタムエージェントを作成して選択しました。
- フィルター変更全体をレビューし、フィルター PRへ Agent Merge を承認しました。
- コンテキスト、モデル、セッション共有、オプションのクラウド委任に関するスラッシュコマンドを確認しました。

## 成果

ワークショップでは、更新した `main` からそれぞれ独立したブランチで 2つの PRマイルストーンを作成しました。

1. **星評価:** 既存の `starRating` と、ゲームカードに明示的な未評価状態を表示します。
2. **フィルターと品質ワークフロー:** フィルターを実装し、指示ファイルを更新して機能へ適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルを作成し、関連テストを追加します。

フィルターの計画から PR作成まで、同じ会話とブランチを使用しました。ワークショップを簡潔にするため、この作業を 1つの PRへまとめました。

## 検証方法の違い

コードを複数の方法で確認しました。自動テスト、自身によるブラウザー確認、MCP経由の Copilot によるブラウザー確認です。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しいレポート形式で結果を報告しました。QA は要件レビューとテストカバレッジとともに、それらの結果をまとめて PR前に確認しました。

追加したテストは本当に不足している部分を埋めるべきです。新しいテストが不要な QA 実行は正しい場合があります。マージ承認前にコードと証拠を確認し、変更後に影響を受ける証拠を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが成果を左右します。このワークショップでは、指示ファイル、スキル、QA プロファイル、MCP server を更新または作成しました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整してください。指示ファイルは標準を定義し、スキルは反復可能なタスクを記述し、カスタムエージェントは専門ロールを定義し、MCP server は外部ツールを接続します。エージェントの要約だけでなく、実際の変更とツール結果を確認してください。

タスクに合わせて **モードとモデル**を選択します。作成前のアプローチ検討には **Plan**、集中した変更への介入には **Interactive**、スコープが明確なタスクには **Autopilot**を使用します。定型的な編集には高速なモデル、複雑な作業には高性能なモデルを選択します。

インフラストラクチャと同じくらい、コンテキストが重要です。作成するもの、理由、方法を明確にすることで、結果は大きく変わります。

## さらに確認できる機能

コアワークフローを完了しました。ほかに確認できる CLI 機能は次のとおりです。

- `/review` を使い、コードレビューエージェントに変更の分析を依頼します。
- `/rubber-duck` を使い、問題を整理して別の視点を得ます。
- `/fleet` を使い、独立したサブタスクを並列調整します。
- `/worktree` を使い、別タスクを隔離します。
- `/delegate` を使い、タスクを Copilot cloud agentへ送信します。

## 次のステップ

ツールの使い方を上達させる最良の方法は、継続して使用することです。本番コード、趣味のコード、長年構想していた小さな app などに活用してください。チームへ学習内容を共有し、チームの知見から学びましょう。いつものように、ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張するには、オプションの [Foundry Backer Conciergeシリーズ][foundry]へ進んでください。他の環境との比較には、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]があります。

## リソース

- [GitHub Copilot CLIについて][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLIでプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
