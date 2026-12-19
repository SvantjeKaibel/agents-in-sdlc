---
title: "レッスン 8 - 機能 PRを作成してマージする"
description: "フィルター、指示ファイル、スキル更新、QA プロファイル、テストをまとめてレビューし、PRを作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター実装、指示ファイルの更新、スキル更新、品質保証 (QA) プロファイル、テストは 1つのブランチに保存されています。これらをまとめてレビューし、プルリクエストを作成します。星評価 PR は開発者自身がマージしましたが、今回は **Agent Merge** に処理を任せます。

> [!NOTE]
> 通常は、機能、指示ファイルの更新、スキル更新、QA エージェントを複数の PRに分けます。このワークショップでは作業を簡潔にするため、フィルターと品質ワークフロー全体を 1つの会話とブランチにまとめ、この PRへ含めています。

このレッスンでは、次のことを行います。

- Agent Merge とマージライフサイクルの自動化を理解します。
- 機能変更全体と検証証拠を確認します。
- フィルター PRを作成します。
- レビュー後にのみ Agent Merge を有効にし、PRがマージされたことを確認します。

## シナリオ

フィルターのワークフロー全体で、Copilot に計画、実装、検証を依頼しました。Tailspin Toysでは、マージの承認を開発者が管理しながら、残りの PR作業を自動化したいと考えています。

## Agent Merge の概要

**Agent Merge** は、プルリクエストをマージ可能な状態にする作業を自動化します。有効化すると、Copilot は失敗した継続的インテグレーション (CI) チェックの修復、レビューコメントへの対応、必要に応じた rebase を進め、リポジトリで許可されている場合は GitHub auto-merge を有効にします。

これまでマージは開発者が **Merge pull request** を選択して実行しました。Agent Merge にその作業を任せることもできます。作業をレビューし、マージ準備が整ったと判断してから Agent Merge を有効にしてください。

## Agent Mergeで PRを管理する

コードの作成が完了したので、まとめてレビューし、PRを作成し、残りの処理を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力してエージェントダイアログを開きます。
3. オプション一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで新しい PRを作成します。
5. `/pr agentmerge` を使って agent merge を有効にします。
6. Copilot は PRの継続的インテグレーション処理を監視します。すべて成功するとマージを実行します。
7. 「PR #14 was squash-merged successfully」のような内容の Copilot メッセージが表示されることを確認します。

> [!IMPORTANT]
> Agent Merge は、必須承認、ブランチ保護、マージキュー、リポジトリ設定、権限不足を回避しません。処理がブロックされた場合は報告された理由を確認し、リポジトリで許可されている場合はレビュー済みのマージを手動で完了してください。

## まとめと次のステップ

コード生成、テスト、検証に加え、プルリクエストの処理まで自動化しました。

- Agent Merge とマージライフサイクルの自動化を理解しました。
- 機能変更全体と検証証拠を確認しました。
- フィルター PRを作成しました。
- レビュー後に Agent Merge を有効にし、PRがマージされたことを確認しました。

次は、コンテキスト、モデル、セッション共有、オプションのクラウド委任など、[Copilot CLI の便利なスラッシュコマンドを確認][next-lesson]します。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
