---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使う場合、コンテキストが重要です。特定の方法でタスクを完了する必要がある場合や、Copilot が知るべき背景情報がある場合は、そのコンテキストへ確実にアクセスできるようにします。特定のコンテキストを Copilotへ共有する方法は複数あります。その中でも重要なのが、コード生成のガイダンスを提供する[指示ファイル][instruction-files]です。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパススコープ指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント規約を Copilotへ伝える仕組みを確認します。
- 現在の指示を使ってフィルター用の最初のデータスライス（publishers ヘルパー）を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。
- 同じプロンプトを再実行し、生成されたコードが新しい標準へ対応することを確認します。
- 指示ファイルの更新とフィルター用スライスを `main`へコミットし、次の演習で更新後のガイダンスを Copilot が使用できるようにします。

> [!CAUTION]
> 生成されたコードは設定した標準の一部と異なる場合があります。Copilot は確率的に動作します。この演習の目的は、指示更新後に動作傾向が変わることを確認することであり、出力を文字単位で一致させることではありません。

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

指示ファイルには 2 種類あります。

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

## 変更用ブランチを作成する

ベストプラクティスに従い、変更用のブランチを作成します。

1. 前の演習から Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使用する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を開始する前に、Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。該当する手順で案内します。

カスタム指示の影響を確認するため、まず現在の指示ファイルを適用したままプロンプトを送信します。後から指示を更新し、同じプロンプトを再送して違いを確認します。

1. 前の演習で開いたエディタータブを閉じ、Copilot が必要なコンテキストだけを参照するようにします。
2. ヘルパーの配置先を Copilotへ伝えるため `src/lib/publishers.ts` を開きます。
3. Chat ビューのエージェントドロップダウンから **Agent** を選択し、ファイル変更を適用させます。

   ![Chat ビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   `src/lib/publishers.ts` を作成または更新し、各出版社の名前と ID を含む全出版社の一覧を返すデータアクセスヘルパーを追加してください。ファイル変更を適用してください。
   ```

5. Copilot はプロジェクトを調査し、ヘルパーファイルとテストへコード更新を適用します。
6. 提案されたヘルパーは、最初の引数として `db` クライアントを受け取り、出版社の型付き配列を返す型付き関数です。これは `.github/instructions/drizzle.instructions.md`（`src/lib/*.ts` に適用）のデータレイヤー規約によるものです。
7. 提案されたコードには TSDoc ドキュメントコメントとファイルレベルのコメントヘッダーがありません。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合でも問題ありません。指示更新後の一貫性向上が目的です。

## 新しいリポジトリ標準を追加する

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

## プロンプトを再実行して変更を確認する

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` を開き、Copilot が正しいファイルへ作業できるようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   `src/lib/publishers.ts` を作成または更新し、各出版社の名前と ID を含む全出版社の一覧を返すデータアクセスヘルパーを追加してください。ファイル変更を適用してください。
   ```

4. 提案されたファイルが次のようなコメントブロックで始まることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に次のような TSDoc コメントが含まれることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しいプロジェクト標準を適用させ、次の演習の基盤となる実際のコードへ反映できました。

## 指示と push をコミットする

指示ファイルはリポジトリ内のほかの資産と同様に管理されます。変更をコミットしてリポジトリへプッシュします。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルウィンドウを開きます。
2. ターミナルから次を実行し、指示更新とヘルパー変更があることを確認します。

   ```bash
   git status
   ```

3. ターミナルで指示更新と Copilot が変更したヘルパー基盤のすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加のサポート更新（テストなど）が表示された場合は、そのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ターミナルでブランチをリポジトリへプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログのドキュメント標準 Issue に関連付けるプルリクエストを作成します。手動でも作成できますが、すでにプロジェクトへ接続済みの GitHubツールを使って Copilot に依頼できます。

> [!NOTE]
> GitHubで操作する最初の演習です。プロジェクトテンプレートには GitHubツールが設定済みで、セットアップは不要です。最初に GitHubツールを使用するときは、VS Codeから GitHubへのサインインが求められる場合があります。表示される手順に従って許可してください。この接続が Model Context Protocol (MCP) をどのように使うかは、後の演習で確認します。

1. Codespace 内の Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェントピッカーで **Agent** を選択します。
3. 指示ファイル更新に関係する Issue を見つけ、現在のブランチから指示更新と新しい publishers ヘルパー基盤を説明する PRを作成するよう Copilotへ依頼します。

   ```
   指示ファイルの更新に関連する Issue を検索してください。現在のブランチから新しい PR を作成し、この PR がその Issue を解決することを明示し、今後のフィルター作業に備えて出版社ヘルパーの基盤も追加したことを記載してください。
   ```

4. Copilot が Issue の検索と PR作成を開始します。
5. Copilot に GitHub操作を実行させる確認が表示されたら、内容を確認して必要に応じて **Allow** を選択します。
6. PR作成後、Copilot に PRをマージし、ローカルブランチを main に戻すよう依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub操作やシェルコマンドの実行確認が表示されたら、内容を確認して必要に応じて **Allow** を選択します。

GitHub Copilot の支援を受けて、プルリクエストを作成してマージできました。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを取得する仕組みを確認し、VS Codeの Copilot Chat を使って次のことを行いました。

- 現在の指示を適用した状態でコード生成プロンプトを送信し、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。
- 同じプロンプトを再実行し、提案コードが新しい標準へ対応することを確認しました。
- 指示ファイル更新とヘルパー基盤を `main`へコミットし、次の演習で利用できるようにしました。

次は、[agent mode][next-lesson]でこれらの指示を使い、Copilot がコードベース全体へ新機能を追加します。

## リソース

- [GitHub Copilot カスタマイズ用の指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
