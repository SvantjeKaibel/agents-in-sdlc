---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に苦しんでいない組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がないためバックログに残った機能要求などがあります。GitHub Copilot の cloud agent は、コード更新や機能追加などのタスクを自律的に実行できます。エージェントが作業を完了すると、レビュー待ちの人間向けドラフト PRを生成します。これにより、定型作業を任せて開発を加速し、開発者は全体像への集中に時間を使えます。

Copilot cloud agentで次の内容を確認します。

- コード生成用の環境をカスタマイズする方法。
- 安全に操作を実行する方法。
- Issue のスコープを明確にする重要性。
- Issue を Copilotへ割り当てる方法。

## シナリオ

Tailspin Toysには解消すべき技術的負債があります。最初のサイト作成を担当した請負業者はドキュメントを理想的な状態で残さず、実際にはほぼ存在しません。まずは、アプリケーション内のすべてのエクスポート関数へ TSDoc ドキュメントコメントを追加することを目指します。

さらに、デザインチームはゲーム発見体験を改善しようとしています。各ゲームの詳細ページに、同じカテゴリーのほかのタイトルを関連ゲームとして表示して、利用者が継続して閲覧できるようにしたいと考えています。現時点では洗練された実装は必要なく、UX の受け入れテストに使える状態が求められています。これはブロッカーですが、現時点ではほかの Issue の優先度が高い状態です。

どちらも優先度が下がりがちなタスクであり、Copilot cloud agentへ割り当てるのに適しています。cloud agent は作業を非同期で進めるため、開発者はほかの作業へ集中し、完了後に Copilot の作業をレビューして期待どおりか確認できます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法で作業を任せられます。割り当てられると、Copilot は進捗を追跡するドラフトプルリクエストを作成し、環境を準備してタスクへ着手します。作業中または完了後に Copilot のセッションを確認できます。提案された解決策をレビューする準備が整うと、プルリクエストで通知されます。

## タスクスコープを明確にする重要性

GitHub Copilot に魔法はありません。考える作業を省略できません。一見簡単な操作でも、詳細を確認すると複雑になることがあります。[Copilot cloud agent のタスクスコープは慎重に設計][cloud-agent-best-practices]してください。AIペアプログラマーとして扱い、段階的に作業し、学び、実験し、調整していきます。生成 AI を使ってもソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習ではカスタム指示と、Copilot を誘導する仕組みを確認しました。カスタム指示のハンズオンを完了していれば `.github/copilot-instructions.md` の動作を確認済みです。まだ完了していない場合は、ここで簡単に確認してください。cloud agentへ作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認し、後からその影響を見つけられるようにします。

リポジトリまたは稼働中の Codespace の GitHub Web UIで次のファイルを開きます。

- `.github/copilot-instructions.md`: 特に TypeScript規約と TSDoc ドキュメントコメントの要件を示す **Code standards** セクションを確認します。
- `.github/instructions/unit-tests.instructions.md`: 指示を `**/*.test.ts` ファイルへスコープする `applyTo` frontmatter を確認します。

次のセクションで `Code lacks documentation` Issue を cloud agentへ割り当てた後、生成されたプルリクエストで TSDoc ドキュメントコメント、TypeScript規約、コメントヘッダーを確認します。これらは指示ファイルから適用されます。後の演習でも再度確認します。

## Copilot cloud agent の開発環境を設定する

コード作成には関係者に関係なく、特定の環境とセットアップスクリプトが必要です。タスクを Copilotへ割り当てる場合も同様です。Copilot は SWE と似た方法で作業を実行します。

cloud agent は作業環境に GitHub Actions を使用します。[setup workflow][setup-workflow] を作成して `.github/workflows/copilot-setup-steps.yml` に設定し、作業開始前に実行できます。これにより、必要な開発ツールと依存関係へアクセスできます。ラボでは環境が事前設定されているため、Node.js、プロジェクト依存関係、エンドツーエンドテスト用ブラウザー、単一 Astro app の移行済みかつ初期データ投入済み SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順に必要な* 最小権限だけを設定します。Copilot の操作には専用トークンが渡されます。
    permissions:
      # セットアップ手順で依存関係のインストールなどを行うためリポジトリをクローンする場合は、`contents: read` 権限が必要です。クローンしない場合は、手順完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / app のセットアップ - Node.js（app は Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストで使用するローカル SQLite データベースを移行して初期データを投入します。
      - name: Set up the database
        run: npm run db:setup
```

このファイルは通常の GitHub workflowですが、重要な点があります。

- `copilot-setup-steps`という単一ジョブを含みます。このジョブは、Copilot がプルリクエストへ着手する前に GitHub Actionsで実行されます。
- `workflow_dispatch` トリガーにより、リポジトリの **Actions** タブから手動実行できます。Copilot に実行させる前に成功をテストする場合に便利です。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、多くのプロジェクトでは情報が古いか、ドキュメント自体がありません。この種の技術的負債は放置されがちで、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメント作成に優れているため、Copilot cloud agentへ割り当てるのに適した Issue です。バックグラウンドで必要なドキュメントを生成し、後の演習で作業をレビューします。

1. 新しいブラウザータブで github.com のリポジトリへ移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` を設定します。
6. **Description** に次を設定します。

    ```plaintext
    組織では、役に立つ場合に関数とメソッドへ TSDoc ドキュメントコメントを含めることが要件です。しかし、最近の更新ではこの基準に従っていません。動作を明確にする箇所にはドキュメントコメントが含まれるよう、既存コードを更新してください。
    ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Copilotへ Issue を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot 割り当ての詳細画面](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの新しいプルリクエスト (PR) を開きます。リストに表示されない場合は、しばらく待ってブラウザーウィンドウを更新してください。
12. 数分後、Copilot が todo リストを作成しているはずです。

> [!NOTE]
> todo リストが PR に表示されるまで数分かかる場合があります。Copilot は環境を準備し（前述の workflow を実行し）、プロジェクトを分析し、問題への最適なアプローチを判断します。

13. リストと実行予定のタスクを確認します。
14. プルリクエストのタイムラインへスクロールし、Copilot が作業を開始した旨の更新を確認します。
15. **View session** を選択します。

  ![Copilot セッション画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新済みインジケーターを確認するにはブラウザーウィンドウの更新が必要な場合があります。

16. ライブセッションをスクロールできることと、Copilot の問題解決過程を確認します。コードの調査、状態の理解、適切な計画の判断、一時停止、コード作成などが含まれます。

この作業には数分かかることがあります。Copilot cloud agent の主な目的の 1つは、タスクを非同期で実行し、開発者がほかの作業へ集中できるようにすることです。Cloud agentに別のタスクを割り当てつつ、アプリケーションへ機能を追加するコード作成に移ります。

## 関連ゲームセクションをゲーム詳細ページへ追加する

前述のとおり、GitHub Copilot cloud agent の大きな利点は作業分担です。開発者は一方のタスクに集中し、エージェントは別のタスクへ取り組めます。関連ゲームセクションの追加に時間がかかるとは限りませんが、その時間をほかのタスクへ使えます。Copilot cloud agentへ割り当てましょう。

1. github.com のリポジトリへ戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` を設定します。
6. **Description** に次を設定します。

    ```markdown
    各ゲームの詳細ページに関連ゲームを表示し、利用者がほかのゲームを見つけられるようにします。デザインチームは UX を検討し、受け入れテストを実施したいと考えています。要件は次のとおりです。

   - 指定されたゲームを除き、同じカテゴリーのほかのゲームを返すデータアクセスヘルパーを `src/lib/` に追加する
   - ヘルパーを使用する「関連ゲーム」セクションをゲームの詳細ページに表示する
   - 関連ゲームがない場合を処理する
   - 新しいヘルパーのユニットテストを作成する
   - PR を作成する前に、すべてのテストが成功することを確認する
   ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Copilotへ Issue を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、Issue の最初のコメントに 👀 が表示され、Copilot が作業中であることが分かります。

![Copilot が作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2つ目のリクエストにも取り組みます。Copilot cloud agent は SWE と同様に作業するため、常時監視する必要はなく、完了後にレビューします。次に、カスタムエージェントの作成と使用へ進みます。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。cloud agent を使うと、Issue を Copilotに割り当て、タスクを非同期で実行できます。技術的負債への対応、新機能の作成、フレームワーク間のコード移行支援が可能です。

確認した概念は次のとおりです。

- コード生成用環境のカスタマイズ。
- 安全な操作の確保。
- Issue スコープを明確にする重要性。
- Issue を Copilotへ割り当てる方法。

cloud agent がバックグラウンドで作業する間、カスタムエージェントの作成と使用へ進みます。[Copilot cloud agent は MCP serverも使用][cloud-agent-mcp]でき、前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot cloud agentについて][copilot-agents]
- [GitHub Issue を Copilotへ割り当てる][assign-issue]
- [Copilot cloud agent セットアップ workflow のベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
