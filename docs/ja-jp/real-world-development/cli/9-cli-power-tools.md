---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキスト管理、モデル選択、セッション共有、オプションのクラウド委任を行うスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLIツールと同様に、GitHub Copilot CLI には操作を行う多くのスラッシュコマンドがあります。これらのコマンドは高度な機能、内部情報、追加の設定オプションを提供します。すでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` を使用しました。ここではほかの便利なコマンドを確認します。

このレッスンでは、次のことを行います。

- `/context` と `/compact` を使い、Copilot の会話コンテキスト管理を確認します。
- `/model` を使って利用可能なモデルを確認します。
- `/share` がセッションをエクスポートまたは共有する方法を学びます。
- 並列作業、worktree、Copilot cloud agentへの委任を行うオプションコマンドを確認します。

## シナリオ

CLI のコアワークフローは完了しました。ここでは、コンテキスト管理、モデル切り替え、セッション共有、必要に応じた [Copilot cloud agent][about-cloud-agent]への委任など、追加機能を確認します。

## Copilot CLI のコンテキストを確認する

規模が大きく複雑なタスクでは、モデルの最大コンテキストウィンドウに達する場合があります。必要に応じて Copilot CLI は会話を自動的に圧縮します。スラッシュコマンドを使うと、開発者自身でコンテキストの確認や圧縮ができます。

1. Codespace に戻り、Copilot CLI が開いていない場合はリポジトリルートから起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム指示、ツール、メッセージ、空き領域によるコンテキストの内訳を確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. 再度 `/context` を実行し、結果を比較します。会話がすでに小さい場合は大きく変わらないことがあります。

> [!NOTE]
> コンテキストウィンドウが埋まると、Copilot CLI は自動的に圧縮します。圧縮のタイミングを開発者自身で選ぶ場合は `/compact` を使用します。無関係なタスクへ切り替えて新しい会話を開始する場合は `/clear` または `/new` を使用します。

## モデルを選択する

モデルごとに得意分野や特性が異なり、開発者ごとの好みもあります。Copilot CLI を使うと、利用可能なモデルの一覧表示と選択ができます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況を確認します。
3. 現在のモデルを保持するか、別のモデルを選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力し、学習内容を共有すると、AIツールの利用方法を改善できます。`/share` コマンドは、セッションを Markdown または HTML ファイルへエクスポートし、共有リンクを作成し、GitHub gist として公開できます。

1. `/help` を実行し、インストール済みバージョンの `/share` オプションを確認します。
2. セッションを共有する場合は、ニーズに合った公開先を選択します。ローカル Markdown エクスポートには `/share file` があります。
3. エクスポートした内容を他者へ送信または公開する前に確認します。セッションエクスポートには、プロンプト、応答、プロジェクト詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有を意図していないリポジトリや会話の内容は公開しないでください。

## オプション: スケールアウトまたは委任

ワークショップのコア作業は完了しました。Copilot CLI には規模の大きなタスク向けのコマンドもあります。

- `/fleet` は独立したサブタスクをサブエージェントへ分割し、並列実行できます。
- `/worktree` は個別タスク用に隔離された Git worktree を作成できます。
- `/delegate` はタスクを Copilot cloud agentへ送信し、非同期で処理させると、プルリクエストを作成する場合があります。

これらのコマンドは、追加の worktree やリモート作業を発生させる可能性があるため任意です。試す前に、新しくスコープを明確にしたタスクを開始し、通常のワークフローで結果をレビューしてください。非同期エージェント作業を詳しく確認する場合は、[cloud agent ワークショップ][cloud-workshop]へ進んでください。

## まとめと次のステップ

Copilot CLI のスラッシュコマンドを使うと、設定、セッション共有、内部の処理状況確認ができます。このレッスンでは次のことを行いました。

- `/context` と `/compact` を使い、Copilot の会話コンテキスト管理を確認しました。
- `/model` を使って利用可能なモデルを確認しました。
- `/share` がセッションをエクスポートまたは共有する方法を学びました。
- 並列作業、worktree、cloud agentへの委任を行うオプションコマンドを確認しました。

Copilot CLI にはほかにもスラッシュコマンドがあり、確認できることはまだ多くあります。[学習内容を振り返り][next-lesson]、学習を続けるための次のステップを確認します。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agentについて][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
