---
title: "レッスン 4 - カスタム指示で Copilot を誘導する"
description: "リポジトリ指示を確認し、ドキュメント規約を追加して、フィルターコードへ適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使う場合、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合は、そのガイダンスを Copilot が利用できる形で用意します。[指示ファイル][instruction-files]には、必要なコードだけでなく、コードの構造方法も記述できます。フィルター機能を作成したので、Copilot が使用した指示を確認し、ドキュメント規約を追加してコードへ適用します。

このレッスンでは、次のことを行います。

- リポジトリ指示とパススコープ指示ファイルがエージェントへどのように届くかを確認します。
- 指示ファイルを更新し、コーディング標準に従わせます。
- 指示ファイルがコードへ与える影響を確認します。

## シナリオ

良い開発チームには、開発プラクティスに関するガイドラインと要件があります。Tailspin Toys では次のルールを定めています。

- コメントはコードを繰り返すのではなく、意図や分かりにくい判断を説明する。
- `db/` と `src/lib/` のエクスポート関数は、目的、パラメーター、戻り値を TSDoc/JSDoc で文書化し、存在する場合は注入可能な `db` 引数も記載する。
- 再利用可能な Astro コンポーネントは `Props` の契約を文書化し、関連コードを変更する際はコメントも最新に保つ。
- 既存のフォーマットと lint ガイダンスを維持する。

指示ファイルを使用して、Copilot がここで示したプラクティスに沿った作業を行える情報を提供します。

## 指示ファイル

カスタム指示を使うと、コンテキストや設定を Copilot に提供し、コーディングスタイルと要件を理解しやすくできます。提案やコードスニペットをより適切にするための強力な機能です。好みのコーディング規約、ライブラリ、コメントの種類などを指定できます。リポジトリ全体の指示や、特定ファイル向けのタスクレベル指示を作成できます。

指示ファイルには 2 種類あります。

- `.github/copilot-instructions.md`: リポジトリへの**すべての**リクエストに Copilotへ送信される単一の指示ファイルです。ほとんどのリクエストで関連する、プロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイルタイプ、タスク向けのガイドラインを提供します。

> [!NOTE]
> その他の指示形式とサポート状況は環境によって異なります。特定の形式を使用する前に、[カスタム指示のサポートリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

まずプロジェクトに含まれる指示ファイルを確認し、変更による影響を理解します。

1. Codespace に戻ります。
2. Codespaces のエディターで `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイダンスを確認します。これらの指示は、このリポジトリ内の Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開いてファイルを確認します。Astro ファイル、Drizzle データレイヤー、テストなどの指示があることを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、指示を適用するファイルを決定する glob を示します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルや既存プロジェクトファイルへのリンクを確認します。これにより、大規模な指示セットを再利用可能な小さなファイルへ分割し、Copilot に参照例を指定できます。

## チームのガイダンスに合わせて指示ファイルを更新する

既存の指示ファイルは良い開始点ですが、不足があります。コアの `copilot-instructions.md` を変更し、新しく生成する TypeScript に TSDoc コメントを追加させます。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを探します。およそ 35 行目付近です。
2. 最後の箇条書きとして、次の内容を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使用する

Copilot CLI は会話の開始時にリポジトリ指示を読み込みます。指示を保存したら、フィルター会話を終了して再開し、機能のコンテキストを失わずに新しいガイダンスを使わせます。

1. フィルター会話が開いている場合は `/exit` を実行して閉じます。Copilot CLI は会話を自動保存します。
2. `game-filters-cli` ブランチのリポジトリルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたらフィルター会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新したガイダンスの適用を依頼します。

   ```plaintext
   指示とコードガイダンスを更新しました。生成したコードをそのガイダンスに合わせて更新してください。
   ```

4. `/diff` を実行し、変更された TypeScript ファイルを確認します。新しく生成された TSDoc コメントがコードを正しく説明していることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルからコンテキストを取得する仕組みを確認し、新しい標準を機能へ適用しました。具体的には次のことを行いました。

- リポジトリ指示とパススコープ指示ファイルがエージェントへ届く仕組みを確認しました。
- コーディング標準に従うため指示ファイルを更新しました。
- 指示ファイルがコードへ与える影響を確認しました。

次は、lint とテストを一貫して実行できるよう、[再利用可能な quality-checks スキルをカスタマイズして実行][next-lesson]します。

## リソース

- [Copilot CLI 用のカスタム指示を追加する][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
