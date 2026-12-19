---
title: "レッスン 2 - 星評価の追加で小さな成果を得る"
description: "GitHub Copilot app で最初のエージェントセッションを開始し、ゲームカードに小さな変更を加えて、最初の pull request としてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

ワークスペースを確認してクイックチャットを試したので、次は**エージェントセッション**を開始し、プロジェクトに最初の変更を加えます。変更は小さくします。ゲームのデータにはすでに星評価がありますが、ホームページのゲームカードにはまだ表示されていません。エージェントに評価を表示させ、変更をレビューして、最初の pull request としてマージします。

このレッスンでは、次のことを行います。

- エージェントセッションを開始し、セッションの構成を確認します。
- プロジェクトに小規模で対象を絞った変更を加えるようエージェントに依頼します。
- ワークスペースの差分ビューで変更をレビューします。
- アプリをローカルで実行し、ブラウザーで変更を確認します。
- 最初の pull request を作成してマージします。

## シナリオ

Tailspin Toys のゲームには星評価を設定でき、ゲーム詳細ページにはすでに表示されています。一方、ホームページのゲームカードに表示されるのはタイトル、カテゴリー、パブリッシャー、説明だけです。最初のセッションの準備運動として、各カードに既存の評価を表示させます。小さく自己完結した変更なので、最初のセッションに最適です。

## セッションの構造

**セッション**は、エージェントが独立したワークスペースで実行する会話です。それぞれのセッションには専用の **git worktree** とブランチが用意されます。そのため、一方のセッションで機能を追加しながら、別のセッションでバグを修正するなど、変更を競合させずに複数の作業を同時に進められます。セッションはリポジトリごとにサイドバーにまとまり、選択すると切り替えられます。

セッションには、エージェントとの**会話**、ファイルの調査や編集に関するエージェントの**ツールアクティビティ**、差分を確認できる**変更済みファイル**の一覧が表示されます。

## セッションを開始して変更を依頼する

新しいセッションを開始して、プロジェクトを確認し、機能を実装します。[アプリのセットアップ][prior-lesson]では、GitHub リポジトリからプロジェクトを追加しました。そのリポジトリで新しいセッションを作成し、変更を依頼します。

1. GitHub Copilot app に戻るか、アプリを開きます。
2. サイドバーの上部にある **+** を選択してセッションを開始します。
3. リポジトリとして `tailspin-toys` を選択します。
4. **new working tree** と、プロンプトボックスの下にある **Interactive** モードを選択します。次のプロンプトを使って変更を依頼します。

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. <kbd>Enter</kbd> を押して、Copilot にプロンプトを送信します。

Copilot app はまず、新しい worktree を作成します。これはプロジェクトを分離して複製したものです。その後、プロジェクトを調べて、機能追加に必要なファイルを探し、コードを作成します。これで Copilot app を使った新機能の追加を開始できました。

## 差分をレビューする

AI が生成した変更は、どれほど小さくてもマージ前にレビューします。Copilot app 内で変更を確認しましょう。

1. アプリの右上にある **Toggle review panel** を選択し、開いたパネルで **Changes** を選択して、変更されたファイルとその差分を表示します。

    ![Create PR の右側にある Toggle review panel ボタンを矢印で示した GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲームの詳細を表示する中心的なファイル `GameCard.astro` にコードが追加されていることを確認します。評価があれば表示し、`starRating` が `null` なら "No rating yet" と表示する、次のような小さなブロックが追加されているはずです。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot は、すべての生成 AI ツールと同様に確率的に動作するため、出力されるコードは上記と異なる場合があります。ただし、おおむね似たコードになります。

## 変更を確認する

ブラウザーを開く前に、エージェントが実行した自動チェックの結果を確認します。数値の `starRating` と、値が `null` の場合の代替表示の両方をテストしていることを確かめます。前提条件が不足していたり、チェックがスキップされていたりする場合は成功とはみなせません。インストールを求められた場合は、承認前に内容を確認してください。

コードを読むだけで動作すると判断するのではなく、Copilot に Web サイトを起動させ、ブラウザーキャンバスで更新された UI を確認します。

> [!TIP]
> Canvas は、Copilot app 内で使えるインタラクティブなウィジェットです。後のレッスンではカスタム Canvas を調べ、自分でも作成します。ここでは組み込みのブラウザー Canvas を使います。

1. 次のプロンプトを送信し、アプリを起動してブラウザー Canvas で開くよう Copilot に依頼します。

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. しばらくするとアプリが起動し、Copilot app 内にブラウザーウィンドウが開きます。
3. 星評価のあるゲームカードで、5 点満点の評価が表示されることを確認します。
4. 確認が終わったら、次のプロンプトを使って、このセッションで起動した開発サーバーを停止させます。

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 最初の pull request を作成してマージする

機能を作成できました。次は、新しいコードを既存のコードベースへマージするための pull request (PR) を作成します。

1. 右上にある **Create PR** を選択します。
2. 求められた場合は **Sign in with your browser** を選択し、画面の指示に従って認証します。
3. リポジトリのポリシーにより、PR を作成する前に該当する Issue が必要だと Copilot が伝えた場合は、その手順に従うよう確認します。
4. Copilot が PR を作成します。
5. チャットのすぐ上にある **PR** バブルを選択して、レビューペインで PR を開きます。必要に応じて内容をレビューします。
6. 準備ができたら **Ready to merge** を選択します。
7. 新しいダイアログで **Merge pull request** を選択し、PR をマージします。

## まとめと次のステップ

GitHub Copilot app を使って、最初の変更をリリースしました。このレッスンでは、次のことを行いました。

- エージェントセッションを開始し、その構成を確認しました。
- ゲームカードに小規模で対象を絞った変更を加えるようエージェントに指示しました。
- ワークスペースの差分ビューで変更をレビューしました。
- アプリをローカルで実行し、ブラウザーで星評価を確認しました。
- PR 1 を作成し、チェックをレビューしたうえで、明示的にマージしました。

次は、[フィルター機能の Issue から開始し、Plan モードと Autopilot モードを使って][next-lesson]、より大きな機能を構築します。

## リソース

- [GitHub Copilot app でエージェントセッションを操作する][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#github-copilot-app-をインストールして構成する
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
