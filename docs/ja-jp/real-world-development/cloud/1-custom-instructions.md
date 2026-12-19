---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使う場合、コンテキストが重要です。特定の方法でタスクを完了する必要がある場合や、Copilot が知るべき背景情報がある場合は、そのコンテキストへ確実にアクセスできるようにします。[指示ファイル][instruction-files]は、Copilot が**何を**実行するかだけでなく、**どのように**実行するかを理解するためのガイダンスです。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパススコープ指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント規約を Copilotへ伝える仕組みを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code ハーネスや CLI ハーネスと異なり、この演習では before/after プロンプトを実行しません。Copilot cloud agent は GitHub Issue で非同期に作業するため、リアルタイムで比較しにくいからです。cloud agent が作成するプルリクエストをレビューする際に、このハーネスで指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

優れた開発チームには、開発プラクティスに関するガイドラインと要件があります。Tailspin Toys では次のルールを定めています。

- データレイヤーには常に単体テストを含める。
- UI はダークモードとモダンな外観にする。
- コードには TSDoc ドキュメントコメントとしてドキュメントを追加する。
- 各ファイルの先頭に、ファイルが行う処理を説明するコメントブロックを追加する。

指示ファイルを使うと、示されたプラクティスに沿ってタスクを実行できる正しい情報を Copilotへ提供できます。

### カスタム指示

カスタム指示を使うと、コンテキストや設定を Copilot に提供し、コーディングスタイルと要件を理解しやすくできます。提案やコードスニペットをより適切にするための強力な機能です。好みのコーディング規約、ライブラリ、コメントの種類などを指定できます。リポジトリ全体または特定のファイルタイプ向けのタスクレベルコンテキストに指示を作成できます。

指示ファイルには 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリへのすべてのリクエストに Copilotへ送信される単一の指示ファイルです。ほとんどの Copilot Chat または CLI リクエストで関連する、プロジェクトレベルの情報を記載します。使用技術、構築対象の概要、ベストプラクティス、グローバルガイダンスなどがあります。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイルタイプ向けに作成できます。TypeScript や Astro などの言語や、UIコンポーネント、単体テスト作成などのタスク向けガイドラインを提供できます。

> [!NOTE]
> IDEで作業する場合、指示ファイルは Copilot Chat でのコード生成にのみ使用され、コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの指示と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルを使用します。
>
> 最後に、Copilot は AGENTS.md や CLAUDE.md を含む、ほかの標準を使った指示ファイルも[サポート][custom-instructions-support]します。

### 指示ファイル管理のベストプラクティス

指示ファイルの作成方法について詳しく説明することは、このワークショップの対象外です。ただし、サンプルプロジェクトの例は代表的なアプローチを示しています。基本的な考え方は次のとおりです。

- `copilot-instructions.md` には、構築対象の説明、プロジェクト構造、グローバルなコーディング標準など、プロジェクトレベルのガイダンスに限定します。
- `*.instructions.md` は、ファイルタイプ（単体テスト、Astroコンポーネント、データレイヤー）や特定タスク向けの具体的な指示を提供します。
- 自然言語を使用します。ガイダンスは明確にし、コードのあるべき形と避けるべき形の例を示します。

指示ファイルを使用する唯一の正解はなく、AI の使用方法にも唯一の正解はありません。実験を通じて、プロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトでは、堅牢な指示ファイル群を用意することをお勧めします。このプロジェクトで指示ファイルを確認すると、[UI更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあることが分かります。
>
> Copilot も指示ファイルの生成を支援できます。表示面によって操作方法は異なります（例: VS Codeでは **Configure Chat → Generate Agent Instructions**、Copilot CLIでは `/init`）。このレッスンでは該当する画面向けに案内します。
>
> テンプレートや開始点を探している場合は、指示ファイル、カスタムエージェント、ほかのリソースが集められている [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

リポジトリに含まれる指示ファイルを確認します。コアの `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルが用意されています。エディターまたは GitHub Web UIで開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下にある **GitHub Actions Workflows** ガイダンスに注目してください。これらは Copilotとのやり取りに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データレイヤー、テストなどの指示があることを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、リポジトリルートからの相対パスで指示を適用するファイルを決定する glob を示します。TypeScript テストファイル（例: `**/*.test.ts`）が対象になります。
5. このプロジェクト向けの単体テスト作成指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾へスクロールします。ほかの指示ファイル（`unit-tests.instructions.md`など）やプロジェクト内ファイルへのリンクを確認します。これにより、大規模な指示セットを再利用可能な小さなファイルへ分割し、コード生成時に Copilot が参照する例を指定できます（パスはリポジトリルートではなく指示ファイルからの相対パスです）。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須になっていません。次の手順で TSDoc ドキュメントコメントとファイルコメントヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

ここで行う編集は 1つだけです。ドキュメントを TSDoc ドキュメントコメントとファイルレベルのコメントヘッダーとしてコード内に記載するプロジェクト全体ルールを追加します。後の演習で割り当てる Issue を処理する際に、cloud agent がこのルールを読み込みます。

編集前に作業ブランチを準備します（cloud agent は Issue の対象ブランチから指示を読み込みますが、編集はクリーンなコミットとして保持します）。

1. Codespace ターミナルから新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md` は Copilotへプロジェクトレベルの情報を提供するためのファイルです。リポジトリのコーディング標準を文書化し、より適切なコード提案を得られるようにします。

1. `.github/copilot-instructions.md` を再度開きます。
2. およそ 27 行目付近の **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準が記載されていますが、コード内ドキュメントのルールがないため、生成されたヘルパーに doc comment がありません。
3. Copilot にファイルコメントヘッダーと TSDoc ドキュメントコメントを追加させるため、既存の標準の直下に次の Markdown を追加します。

   ```markdown
   - エクスポートするすべての関数には、その目的、パラメーター、戻り値を説明する TSDoc コメントを付けます。
   - インポートやコードの前に、ファイルの目的を説明するコメントブロックを追加します。
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリレベルの `.github/copilot-instructions.md` はグローバルガイダンスに、特定言語・ファイルタイプ・タスク向けには `*.instructions.md` を使用できます。追加した doc comment ルールなどのプロジェクト全体標準には、リポジトリレベルのファイルが適しています。

## 指示の更新をコミット、プッシュ、マージする

cloud agent は Issue が対象とするブランチから指示ファイルを読み込みます。次の演習で Issue を Copilot に割り当てる場合、Copilot は `main` からブランチを作成するため、指示の変更を `main` に反映しておく必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開いてマージします。その後、cloud agent は次の演習で割り当てる Issue を処理する際にこの指示を読み込みます。

> [!TIP]
> このワークショップを簡潔に進めるため `main` で直接作業する場合は、ブランチを省略して `main`へ直接コミットできます。ブランチ手順は、実際のプロジェクトで行う処理を再現するために用意されています。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。このハーネスの残りの演習で cloud agent が作成するプルリクエストで、この標準が適用される様子を確認します。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot カスタマイズ用の指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイル、カスタムエージェント、ほかのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
