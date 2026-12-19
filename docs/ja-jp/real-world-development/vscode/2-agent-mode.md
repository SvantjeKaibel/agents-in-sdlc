---
title: "演習 2 - Copilot Agent Modeで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの単純な更新でも、複数ファイルの変更やテスト実行などが必要になることがあります。開発者のフローでは、必要なファイルを探し、変更を加え、テストを実行し、デバッグし、抜けていたファイルを見つけ、さらに更新する……という作業が繰り返されます。

ここで Copilot Agent Mode が役立ちます。

Copilot Agent Mode は IDEでより自律的に動作します。開発者のように、既存のプロジェクト構造を調査し、必要な更新を実行し、テストなどのタスクを実行し、見つかった問題を自動修正します。Agent Mode を使ってサイトへ新機能を追加する方法を確認します。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる体験向けに設計されています。agent mode は IDEでタスクを実行し、迅速なフィードバックと対話を可能にします。cloud agent はチームメンバーと同様に非同期で動作し、Issue とプルリクエスト経由でやり取りする相方です。

この演習では、次の方法を学びます。

- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定し、統合された変更を行う仕組み。
- GitHub Copilot Agent Mode が UI とデータレイヤーへ新機能を実装する方法。
- Copilot Agent Mode が生成した変更とテストをコードベースへマージする前にレビューする方法。

## シナリオ

ゲーム数が増えるにつれて、利用者がカテゴリーと出版社でフィルターできる必要があります。前の演習で publishers ヘルパーを追加したため、Copilot Agent Modeを使って残りのデータレイヤー、UI、テストを完成させます。

## Tailspin Toys サイトを実行する

変更を加える前に、Tailspin Toys サイトを確認して現在の機能を理解します。

このサイトはボードゲーム向けクラウドファンディングプラットフォームです。ゲームの一覧表示と詳細表示を提供します。単一の Astro appとして構成され、ビルド時にページを静的 HTMLとしてレンダリングします。ページは Drizzle ORM を通じて frontmatter 内からローカル SQLite データベースへ直接クエリします。個別のバックエンド API やクライアントサイド UIフレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、標準 DOM API を使う小さなスコープの Astro `<script>` でインタラクティブ機能を追加します。

### サイトを起動する

単一の Astro 開発サーバーを起動する `npm run dev` タスクがあります。GitHub Codespace で次の手順を使って実行します。

1. Codespace に戻ります。前の演習から `main` にいるはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して Codespace 内に新しいターミナルウィンドウを開きます。
3. フィルター作業用の新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドでサイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備が完了すると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くブラウザーウィンドウを求めるダイアログが表示された場合は、**x** を選択して閉じてください。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながらターミナルの Astro サーバーアドレス `http://localhost:4321` を選択してサイトを開きます。

> [!NOTE]
> Codespace を使用している場合、ターミナルから localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/`へ自動リダイクトします。これは Web サーバーをホストする Codespace へのプライベートトンネルです。

### サイトを確認する

サイトが起動したら機能を確認します。主な機能は次のとおりです。

- **Home Page**: ボードゲームのタイトル、画像、説明を一覧表示します。
- **Game Details Page**: ゲームを選択すると、タイトル、説明、出版社、カテゴリーなどの詳細ページへ移動します。

## Copilotでバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を開始する前に、Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。該当する手順で案内します。

サイトの最初の実装は動作していますが、新しい機能を追加して拡張します。まずバックログを確認します。テンプレートからプロジェクトを設定すると、Issue のバックログが自動的に作成されます。GitHub Copilot にその項目を一覧表示してもらいます。

1. Chat ビューのエージェントドロップダウンから **Agent** を選択します。**Agent** エージェントはプロジェクト全体の変更を計画・実装し、ターミナルコマンドを実行し、ツールを呼び出します。

   ![Chat ビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者は特定のモデルを推奨しているわけではありません。このワークショップ作成時には Claude Sonnet 4.5 を使用し、そのため手順に含めています。モデルによっても提案はある程度一貫することを期待しています。ただし、LLM は確率的に動作するため、ワークショップで示される出力と異なる提案を受ける場合があります。これは正常で想定される動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP コマンドを使用する場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilotへ送信し、バックログ Issue を確認します。

   ```plaintext
   GitHub リポジトリのバックログ項目を一覧表示し、利用者にとって最も役立つものを基準に優先順位付けしてください。
   ```

4. コマンドの実行確認として **Continue** を選択し、すべての Issue を一覧表示します。
5. 生成された Issue 一覧を確認します。

利用者へ最も役立つ項目を基準に、Copilot が優先順位付けまで行うことを確認します。

## 指示ファイルを確認する

エージェントへコード生成を開始させる前に、Copilot に作業コンテキストを提供する指示ファイルを確認しておくのがよいです。[user interface (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) ファイルを使用し、サイトへ機能を追加する方法に関するコンテキストを確認します。

1. Codespace の `.github/instructions/ui.instructions.md`へ移動します。
2. 機能追加への全体的なガイダンスを確認します。次の内容があります。
   - アーキテクチャ概要。
   - コンポーネント設計、テスト容易性、アクセシビリティの原則。
   - 次のようなファイルタイプ向けの指示ファイルへのリンク。
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指示ファイルはほかの指示ファイルやプロジェクト内ファイルを参照できます。パスは指示ファイルの位置からの相対パスです。これにより再利用、複雑な指示の分割、管理しやすい単位への分割、例やテンプレートの提供が可能になります。

## フィルター機能を実装する

フィルターを完成させるには、少なくとも次の 3つの更新が必要です。

- データレイヤー (`src/lib/`) のフィルターロジックを追加または改良する。
- フィルター動作のテストを追加または更新する。
- ゲーム一覧ページへフィルター UI を追加または更新する。

マージ前にテストを実行し成功させる必要があります。Copilot Agent Modeでこれらのタスクを実行できます。機能を追加します。

1. 現在の Copilot 会話を継続するか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** を順に選択し、指示ファイルとして指定します。

   ![UI指示ファイルを選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントドロップダウンで **Agent** を選択したままにします。

   ![Chat ビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** を選択したままにします。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトを Copilotへ送信します。

   ```plaintext
   バックログにある関連 GitHub Issue の要件に基づき、出版社とカテゴリーでフィルターできるようサイトを更新してください。前の演習で出版社ヘルパーを作成済みなので、その成果を維持・改善しながら、残りのデータ層、UI、テストを完成させてください。完了前にすべてのテストが成功することを確認してください。サーバーはすでに起動しているため、起動する必要はありません。
   ```

6. Copilot がプロジェクトを調査し、必要な機能に関連するファイルを特定する様子を確認します。データレイヤー ヘルパー、UI、テストが特定されます。続いてファイルを変更し、テストを実行します。

   ![Copilot がプロジェクトファイルを調査する様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> プロジェクト調査、ファイル変更、テスト実行などが順に行われます。タスクとコードベースの複雑さに応じて数分かかる場合があります。作業中にコードエディターへ **Keep** と **Undo** ボタンが表示される場合があります。Copilot が完了すると、すべての変更について **Keep** または **Undo** を選択できます。作業中に選択する必要はありません。

7. Copilot の確認が表示されたら、**Continue** を選択してテストを実行します。

   ![テスト実行を確認する Copilot Chat ペインのダイアログを示すスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止やテスト失敗が発生する場合があります。問題ありません。Copilot はコード生成とテストを繰り返し、タスク完了時にエラーがない状態を目指します。

   ![Copilot Agent Modeの Copilot Chat セッション完了例を示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードで潜在的な問題がないか確認します。

> [!CAUTION]
> Copilot またはほかの AIツールが生成したコードは、必ずレビューしてください。

10. 実行中のサイトをブラウザーで開き、新機能を確認します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys サイトへ新機能を追加する方法を確認しました。次のことを学びました。

- GitHub Copilot Agent Mode が UI とデータレイヤーにまたがる新機能を実装する方法。
- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定し、統合された変更を行う方法。
- Copilot Agent Mode が生成した変更とテストをコードベースへマージする前にレビューする方法。

次は、[Playwright MCP serverで機能をテスト][next-lesson]し、この機能のプルリクエストを作成します。

### ボーナス確認演習 - ページネーションを実装する

ゲーム数が増えると、ページネーションが必要になります。この演習で学んだスキルを使い、Copilot にページネーションの実装を依頼してください。考慮事項は次のとおりです。

- 既存の指示ファイルを含む、既存のベストプラクティスに従う。
- ページサイズを利用者が選択できるか、固定値にするかなど、実装方法を検討する。
- プロンプトには、希望する実装を Copilotが作成できる十分なガイダンスを含める。
- GitHub Copilot と反復的にやり取りし、変更やコンテキストを依頼する場合があります。これは Copilotを使う標準的なフローです。

## リソース

- [Copilot ask、edit、agent mode: 内容と使用場面][choose-mode]
- [VS Code の Agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
