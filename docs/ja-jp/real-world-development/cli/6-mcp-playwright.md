---
title: "レッスン 6 - Playwright MCPで機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルター機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを作成するだけでは、開発は完了しません。データ、外部サービスとの連携、Copilot が利用できる追加の自動化も必要です。ここで MCP server が役立ちます。MCP server を使うと、Copilot CLI に組み込まれた機能だけでなく、追加のツールやサービスへアクセスできます。

このレッスンでは、次のことを行います。

- Model Context Protocol (MCP) と、Copilot CLI が MCP を使う仕組みを理解します。
- Playwright MCP server が未設定の場合は追加します。
- エージェントにブラウザー操作を依頼し、フィルター機能を確認します。

## シナリオ

単体テストやエンドツーエンドテストも重要ですが、UI の更新を検証するには実際に UI を操作する必要があります。Copilot に利用者と同じ操作でサイトを使わせることで、変更による動作をより確実に自動検証できるようになります。

## Model Context Protocol (MCP)とは

[Model Context Protocol (MCP)][mcp-blog-post]は、AI エージェントが外部ツールやサービスと通信するための仕組みです。MCP を使うと、AI エージェントはリアルタイムで外部ツールやサービスと通信でき、最新情報へアクセスし、開発者に代わって操作を実行できます。

これらのツールとリソースには MCP server を経由してアクセスします。MCP server は、AI エージェントと外部ツールやサービスの橋渡しをします。各 MCP server は、エージェントが利用できるツールとリソースのセットを提供します。

代表的な MCP server は次のとおりです。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、Issue、プルリクエストを管理する API へアクセスできます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化を提供します。

ほかにも多くの MCP server があり、GitHub はエコシステムの発見と貢献を促進する [MCP registry][mcp-registry] を提供しています。

> [!CAUTION]
> MCP server はプロジェクトの他の依存関係と同じように扱ってください。利用前にソースコードを確認し、公開元を検証し、セキュリティへの影響を検討してください。

## Playwright MCP server を追加する

Playwright MCP server がまだ利用できない場合は追加し、Copilot が利用者と同じようにサイトを操作できるようにします。

> [!NOTE]
> Playwright MCP がすでに Copilot CLIへ設定されている場合は、セットアップを省略して次のセクションへ進んでください。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力し、MCP server 追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. name に `playwright` を入力し、<kbd>Tab</kbd> を押します。
4. <kbd>Enter</kbd> で server type として **STDIO** を確認し、<kbd>Tab</kbd> を押します。
5. 次のコマンドを **Command** ダイアログへ貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して、新しい MCP server を保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを終了します。

## Playwright 経由で機能を確認するよう Copilot に依頼する

これまで手動で機能の動作を確認しました。今度は Copilot で利用できる Playwright MCP server を使って、同じ確認を行います。

1. 次のプロンプトで、Playwright MCP server を使って機能を検証するよう Copilot に依頼します。

   ```plaintext
   アプリを起動し、Playwright MCP を使用して Issue と計画に照らしてフィルター機能を確認してください。変更は行わず、動作する項目と問題がある項目を報告してください。完了したら、起動したサーバーを停止してください。
   ```

> [!NOTE]
> Copilot は多くの場合 MCP server の使用を自動判断するため、明示的に指示する必要はありません。ただし、使用するツールが分かっている場合は案内することで、より一貫した結果を得やすく、不要なトークン消費も抑えられます。

2. Copilot がブラウザーで実行する確認手順を確認します。
3. レポートを読み、すべてが期待どおり動作するか確認します。

Copilot はサーバーを起動し、Playwright でサイトを操作し、サーバーを停止してレポートを返します。

## まとめと次のステップ

Playwright MCP server を使い、Copilot CLI から実際のブラウザーで機能を確認できました。まとめると次のとおりです。

- Model Context Protocol (MCP) と、Copilot CLI の MCP 連携を理解しました。
- 未設定の場合は Playwright MCP server を追加しました。
- エージェントにブラウザー操作を依頼し、フィルター機能を確認しました。

次は、スキルとブラウザーツールを専門ロールとして統合する [QA カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCPとは、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP server を追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
