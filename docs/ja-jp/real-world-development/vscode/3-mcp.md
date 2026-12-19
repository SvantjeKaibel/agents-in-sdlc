---
title: "演習 3 - Playwright MCP serverで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

Agent modeでフィルター機能を作成しました。プルリクエストを作成する前に、ブラウザーで実際に動作することを確認します。アプリを自分で操作する代わりに、**Playwright MCP server** を接続し、Copilot に実ブラウザーを操作して機能をテストさせます。その後、ブランチを公開して PRを作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP server が Copilot に新しいツールを提供する仕組みを学びます。
- Playwright MCP server をワークスペースへ追加します。
- Copilot にブラウザーを使ってフィルター機能を手動テストするよう依頼します。
- ブランチを公開し、フィルター作業用のプルリクエストを作成します。

## Model Context Protocol (MCP)とは

Agent mode はエディター外へアクセスできると、さらに強力になります。Model Context Protocol (MCP) は、Copilot が外部ツールやサービスと対話するための標準的な仕組みです。

![Agent mode の内部と、コンテキスト、LLM、MCP serverや VS Code 拡張機能から提供されるツールとの対話を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部ツールやサービスと通信するための方法を提供します。MCP を使うと、エージェントはリアルタイムで外部ツールやサービスと通信し、リソースから最新情報へアクセスし、ツールを使って開発者に代わって操作を実行できます。

これらのツールとリソースには MCP server を経由してアクセスします。MCP server は、AI エージェントと外部ツールやサービスの橋渡しです。既存 APIや NPMパッケージなどのローカルツールなど、外部ツールとの通信を管理します。各 MCP server は、エージェントが利用できるツールとリソースのセットを提供します。

代表的な MCP server は次のとおりです。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する APIへアクセスできます。リポジトリ作成、既存リポジトリ更新、Issue とプルリクエストの管理などを AI エージェントが実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化を提供します。Web ページへ移動し、フォームへ入力し、ボタンを選択する操作などを AI エージェントが実行できます。

ほかにもさまざまなツールとリソースへアクセスする MCP serverがあります。GitHub はエコシステムの発見と貢献を促進する [MCP registry](https://github.com/mcp) を提供しています。

> [!CAUTION]
> セキュリティの観点では、MCP server をプロジェクトのほかの依存関係と同じように扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティへの影響を検討してください。信頼できる MCP serverだけを使用し、機密リソースや操作へのアクセスを慎重に許可してください。

## MCP 設定を確認する

`.vscode/mcp.json` ファイルは、この VS Codeワークスペースで利用可能な MCP server を設定します。

1. Codespace の `.vscode/mcp.json` を開きます。
2. 次のように、すでに設定された `github` server が表示されます。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクトテンプレートに含まれるため、前の演習で Copilot がバックログ Issue を読み込めました。[リモート GitHub MCP server][remote-github-mcp-server]を使用するためローカルへインストールする必要はありません。VS Code が HTTP経由で接続し、Copilot がツールを最初に使用するときに GitHubへ認証します。

## Playwright MCP server を追加する

次に 2つ目の server を追加します。[Playwright MCP server][playwright-mcp-server]は Copilot に制御可能なブラウザーを提供します。機能テストに必要なツールです。

1. `.vscode/mcp.json` に、`github` と並べて `playwright` エントリを追加し、ファイルを次の形式にします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` server と異なり、`playwright` は**ローカル** serverです。VS Code が `npx @playwright/mcp@latest` を実行してローカルで起動します。`--headless` フラグはブラウザーを表示ウィンドウなしで実行するよう Playwright に指示します。Codespaceには表示デスクトップがないため、このフラグが必要です。

> [!NOTE]
> Tailspin Toys プロジェクトではすでに Playwright をエンドツーエンドテストに使用しているため、ブラウザーは通常インストール済みです。Copilot がブラウザー不足を報告した場合は、`npx playwright install chromium` の実行を依頼し、再試行してください。

## server を起動して信頼する

VS Codeは MCP server を**オンデマンド**で起動します。Copilot が server のツールを初めて必要とするとき、VS Code が起動して信頼の確認を求めます。

1. `.vscode/mcp.json` の `playwright` エントリ上部に表示される **Start** アクションを選択し、server を起動して設定が正しいことを確認します。
2. VS Code が server を信頼する確認を求めた場合は、設定を確認して信頼を選択し、server を起動できるようにします。

手動起動は任意です。省略した場合は、次のステップで Copilot がツールを初めて必要とするときに VS Code が server を起動し、信頼を確認します。

## フィルター機能をテストする

[Playwright MCP server][playwright-mcp-server]は Copilot に操作可能な実ブラウザーを提供します。開発者が app を操作して確認する代わりに、エージェントがページを開き、フィルターを適用し、結果をまとめて返せます。これは会話を離れずに機能が期待どおり動作するかを確認する最速の方法です。

内部では、Playwright MCP server はスクリーンショットではなく、ページの[アクセシビリティツリー][playwright-mcp-server]を使用します。ボタン、リンク、リスト項目など、ラベル付きの構造化要素を支援技術と同様に判断します。機能確認に加えて、軽いアクセシビリティ確認にも利用できます。

server を接続し app を実行したら、Copilot にフィルター機能を確認させます。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server経由でブラウザーを起動し、各ステップを実行して結果を報告します。Issue の受け入れ基準と照合し、問題があればフォローアップで修正を依頼するか、プルリクエスト作成前にコードへ戻してください。

> [!NOTE]
> このテストには app が `http://localhost:4321` で実行されている必要があります。開発サーバーを停止した場合は、プロンプト送信前に再起動します。Copilot が Playwright MCP serverを初めて使用する場合、ブラウザーのダウンロードが必要になることがあります。ブラウザー不足が報告された場合は、`npx playwright install chromium` を実行させて再試行してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認できたので、チームがレビューできるプルリクエスト (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルへ移動し、Copilot が行った変更をレビューします。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンでコミットメッセージを生成します。

   ![変更内容を示す Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリへプッシュします。

## プルリクエストを作成する

プルリクエストの作成方法には、github.com、GitHub コマンドラインインターフェイス (CLI) などがあります。すでに GitHub Copilot を使っているため、Copilot に作成を任せます。関連 Issue を見つけ、Issue に関連付けられた PRを作成できます。

1. Copilot Chat パネルへ移動し、**New Chat** を選択して新しいセッションを開始します。
2. エージェントドロップダウンで GitHubツールを使用できるよう **Agent** を選択します。
3. Copilot に PR作成を依頼します。

   ```plaintext
   リポジトリでカテゴリーと出版社によるフィルターに関連する Issue を検索してください。現在のブランチから新しいプルリクエストを作成し、正しい Issue に関連付けてください。
   ```

4. 必要に応じて **Continue** を選択し、情報収集と操作を許可します。GitHubツールを初めて使用するときは GitHub認証を求められる場合があります。表示される手順に従って許可してください。
5. Copilot が Issue を検索し、正しい Issue を見つけて PRを作成する様子を確認します。
6. Copilot が生成したリンクを選択してプルリクエストを確認します。今は**マージしないでください**。

## まとめと次のステップ

この演習では次のことを行いました。

- Model Context Protocol (MCP) と、MCP server が Copilot に新しいツールを提供する仕組みを学びました。
- Playwright MCP server をワークスペースへ追加しました。
- ブラウザーでフィルター機能を手動テストし、公開前に動作を確認しました。
- ブランチを公開し、フィルター作業のプルリクエストを作成しました。

MCP server を使って機能をテストしましたが、MCP は Copilot の拡張方法の 1つにすぎません。次は[カスタムエージェントを作成][next-lesson]し、アクセシビリティレビューなどの集中タスクを効率化します。

## リソース

- [MCPとは、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
