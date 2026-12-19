---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、ユーザー体験の改善と機能追加という 3つのタスクを Copilot cloud agentへ依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクの進捗を監視できることも重要です。

cloud agentへ割り当てたタスクを管理するツールは複数あり、github.com の[エージェントページ][agents-page]があります。この mission controlでは、開いているプルリクエスト (PR) を持つすべてのエージェントタスクを確認できます。実行された操作を確認し、進行中のセッションへ追加の誘導もできます。

このレッスンでは、次のことを行います。

- エージェントページで cloud agent タスクを監視します。
- 実行中セッションへ追加機能を依頼します。

## シナリオ

ハイコントラストモードの作成をエージェントへ依頼した後、チームはライトモードも追加するとよいと判断しました。サイトのスタイル更新と切り替え機能の実装がすでに進行中なので、そこへライトモードも含めるのが自然です。エージェントへハイコントラストに加えてライトモードも追加するよう誘導します。

## Copilot cloud agent タスクを確認する

Copilot cloud agentへ割り当てたタスクの現在の状態を確認します。

1. [Copilot エージェントページ](https://github.com/copilot/agents)へ移動します。
2. メインペインと左ペインのタスク一覧を確認します。Copilotへ割り当てたタスクが表示されます。例:
    - コードベースのドキュメント更新。
    - ゲーム変更用 API の生成。
    - サイトへハイコントラストモードを追加。
3. 実行中のタスクを 1つ選択します。Copilot が実行したタスクを確認します。次のような内容があります。
    - リポジトリからコードをチェックアウト。
    - Copilot の作業環境を作成。
    - MCP server をセットアップ。
    - 割り当てられたタスクを完了するための各ステップ。

> [!NOTE]
> 表示される正確な手順は、Copilot の作業状態と選択したアプローチによって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。追加監視用に PR と変更ファイルを確認できます。

## cloud agent を誘導する

現在アクティブなタスクを確認したので、ハイコントラストモードの作業中にライトモード切り替えを追加するよう Copilotへ依頼します。

1. ハイコントラストモード追加を指すセッションを選択します。Copilotが使用する名前と現在の作業状態によって正確なタイトルは異なります。

    ![mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップ完了と作業開始が表示されるまで数分間セッションを確認します。次のようなメッセージが表示され始めたら開始されています。
3. **Steer active session while Copilot is working** ダイアログへ次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Steer active session while copilot is working ダイアログを示すエージェントページのスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、処理フローへ追加することを確認します。

## Copilot に作業を任せる

前と同様に、Copilot が更新されたタスクへ着手します。メッセージ送信時に進行中だったステップを完了した後、新しいリクエストを処理フローへ組み込みます。

作業には数分かかるため、ここまで学んできた内容を振り返るよいタイミングです。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent タスクの中央ハブである Copilot エージェントページを確認しました。この mission controlでは、実行中・完了済みのタスクを追跡し、作業を確認し、進行中のタスクへ追加ガイダンスを与えられます。

確認した概念は次のとおりです。

- mission control とエージェントページで cloud agent タスクを監視しました。
- 実行中セッションへ追加機能を依頼しました。

Copilot がアクセシビリティ機能の実装を完了したら、[作成されたプルリクエストへの反復改善][next-lesson]へ進みます。

## リソース

- [Copilot エージェントページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業へ反復改善を加える →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
