---
title: "レッスン 5 - quality-checks スキルをカスタマイズして使う"
description: "既存の quality-checks スキルを確認し、レポート形式をカスタマイズして、フィルター機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、ソフトウェア開発には多くの作業があります。これまでに、コードが正しく動作することを手動で確認し、指示ファイルでコーディング標準に従わせました。では、テストや lint、継続的インテグレーション (CI) のほかの作業はどうでしょうか。

こうしたタスクには、**エージェント スキル**が適しています。スキルを使うと、Copilot がテストなどの操作を適切に実行できるようになります。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` スキルを確認します。
- 結果の表示形式をカスタマイズします。
- スキルを再読み込みして実行します。

## シナリオ

Tailspin Toys では、単体テスト、lint、型チェックに `quality-checks` スキルを使用します。チームは、結果を読みやすくするためにレポートを改善したいと考えています。

## 指示、スクリプト、リソース

エージェント スキルは、エージェントが必要に応じて読み込む、再利用可能なタスク指示、実行可能なスクリプト、サポート リソースをまとめたものです。基本的には、スキル名のフォルダーと、その中にある `SKILL.md` という Markdown ファイルで構成されます。この Markdown ファイルには、スキルの内容を定義する `name` と `description` の frontmatter、スキルの概要、呼び出すタイミングのガイダンスが含まれます。呼び出されたスキルが使用するスクリプトやリソースを、サブフォルダーに含めることもできます。

> [!NOTE]
> スキルに追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` スキルは、プロジェクトにあるコマンドを使用するため `SKILL.md` のみで構成されています。

スキルは、チームで共有して再利用できるようプロジェクトの `.github/skills` フォルダーに配置するか、ユーザーのスキル フォルダー `~/.copilot/skills` に配置できます。

## スキルを確認する

Tailspin Toys チームが単体テスト、lint、型チェックを実行するために作成した `quality-checks` スキルを確認しましょう。

1. Codespace に戻ります。Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭の `name` と `description` を読みます。`description` は、Copilot がこのスキルを呼び出すタイミングを判断するために使われます。
3. 指示を読み、テストと lint の手順がどのように説明されているかを確認します。
4. まだ **Results output formatting** セクションがないことを確認します。

## 変更前にスキルを実行する

Copilot CLI または自然言語を使って、スキルを直接呼び出せます。まず、Copilot に 3 種類のチェックを実行するよう依頼します。

1. Interactive モードでフィルター機能についての会話に戻ります。
2. 次のプロンプトを送信します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

実行した内容と結果に加えて、ツールが報告した情報も含む、より詳しいレポートが必要です。スキルを更新してその形式でレポートを作成するようにします。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. 次のセクションをファイルの末尾に追加します。

   ```markdown
   ## 結果の出力形式

   完了後、実行した各コマンドと、その結果が成功、失敗、または実行不能のいずれかを報告します。ツールが報告した場合に限り、テスト件数、所要時間、エラー、警告、その他の指標を含めます。失敗や実行不能な項目がある場合は、次に必要な対応を示します。スキップされたチェックや未完了のチェックを、成功したと表現してはいけません。
   ```

3. ファイルは自動的に保存されます。

## 更新したスキルを実行する

変更を反映したスキルを実際に使ってみましょう。Copilot CLI では、会話を再起動せずに編集したスキルを再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 先ほどと同じプロンプトを送信します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 新しいレポートを確認し、最初の結果と比較します。

## まとめと次のステップ

既存のエージェント スキルをカスタマイズして使用しました。このレッスンでは、次のことを行いました。

- 単体テスト、lint、型チェックを実行する `quality-checks` スキルを確認しました。
- 結果の表示形式をカスタマイズしました。
- スキルを再読み込みして実行しました。

この変更は、フィルター機能のプルリクエストにも含まれます。次は、[Playwright MCP server][next-lesson] を通じて Copilot がサイトを直接操作できるようにします。

## その他のスキルの例

以下のコミュニティの例は参考資料です。追加の作業ではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションのワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図と、同梱されたエクスポート スクリプト: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
