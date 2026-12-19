---
title: "演習 5: GitHub Copilot の作業へ反復改善を加える"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加に関する複数のタスクで GitHub Copilot を使用しました。コードへドキュメントを追加し、デザインチームが反復改善できる関連ゲーム機能を作成し、ハイコントラストモードとライトモード切り替えを含むアクセシビリティ機能を実装しました。コード変更を確認し、必要に応じて Copilot へフィードバックして作業を改善します。

### シナリオ

これまで何度も説明したように、ソフトウェア設計と DevOps の基本は生成 AI を導入しても変わりません。生成されたコードは常にレビューし、通常の DevOps プロセスを適用します。そのため、チーム全体のレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能を作成する GitHub Copilot の提案を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は監督なしで非同期にタスクを実行するため、安全性を確保するためのセキュリティ制約があります。具体的には次のとおりです。

- Copilot はリポジトリへの読み取り権限を持ち、コード用ブランチにのみ書き込み権限を持ちます。
- cloud agent は GitHub Actions 内で、作業用の一時的で分離された環境を作成します。
- GitHub Actions workflow は人間の承認を得てから実行する必要があります。
- MCP server を含む外部リソースへのアクセスは、既定で[制限][agent-firewall]されます。

## 生成されたドキュメントをレビューする

GitHub Copilot cloud agent が生成した最初のプルリクエスト (PR) である、コードへのドキュメント追加から確認します。この作業は github.com の標準 PRインターフェイスで行います。

> [!NOTE]
> PRを確認すると、GitHub Copilot がファイアウォールによりブロックされている旨の警告が表示される場合があります。これは想定された状態です。外部リソースへのアクセスは既定で制限され、外部 MCP serverへの呼び出しも対象です。必要に応じて、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリへ戻ります。
2. **Pull Requests** を選択してプルリクエスト一覧を開きます。
3. **Add missing documentation** またはそれに近いタイトルのプルリクエストを開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、プルリクエストには **[WIP]** フラグが表示されます。その場合は Copilot の完了を待ちます。数分かかることがあります。

4. 準備が整ったら **Files changed** タブを選択し、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく作成された TSDoc ドキュメントコメントなどを含む更新コードを確認します。正確な変更内容は異なる場合があります。

   スキャンする際は、TSDoc ドキュメントコメント、TypeScript規約、コメントヘッダーを確認します。これらは演習 2の開始時に確認したカスタム指示ファイルから適用されています。

6. 更新内容を確認し問題がない場合は、**Conversation** タブへ戻って下へスクロールします。
7. 一部の workflow が承認待ちになっているインジケーターが表示されます。
8. workflow が承認待ちの場合は、**Approve and run workflows** を選択します。

   ![workflow を承認して実行する画面](../../../_images/shared-approve-workflows.png)

9. workflow がチェックセクションへキューに入ります。問題がなければ、単一 Astro app のプロジェクトチェックが成功します。完了まで数分かかることがあります。

## GitHub Copilotへ変更を依頼する

Copilot のプルリクエスト作業は一方的ではありません。プルリクエスト内のコメントやコードのインラインコメントで Copilot をタグ付けすると、ほかのチームメンバーと同様にフィードバックできます。Copilot がコメントを検出し、新しいセッションを開始して対応します。結果は確率的であるため、依頼内容を固定的に示すことはできません。Copilotへの依頼例は次のとおりです。

- 各コードファイルの先頭へ、ファイルの目的を簡潔に説明するコメントヘッダーを追加する。
- TypeScript ファイルと Astro ファイルへ TSDoc ドキュメントコメントを追加する。
- Astro app の構造を説明する README を作成する。

1. 生成されたドキュメントへ変更を依頼するコメントを追加し、ほかのユーザーと同様に **@copilot** をタグ付けします。上記の案またはコードベースで確認したいほかの提案を使用します。
2. **View Session** を選択し、Copilot の作業を確認します。Copilot が更新用の新しいセッションを開始します。
3. **Back to pull request** を選択してプルリクエストへ戻ります。

    ![Back to pull request 画面](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、プルリクエストへ新しいコミットが追加されます。
5. **Files changed** タブを選択して変更をレビューします。

満足するまで反復改善を続けられます。満足したら、PRをドラフトから readyへ変更し、mainブランチへマージします。

![PRを readyへ変更する画面](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページへ関連ゲームを表示する Issue を解決するために Copilot が生成した PRへ戻ります。

1. GitHub.com のリポジトリへ戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** またはそれに近いタイトルの PRを選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 更新内容を確認し問題がない場合は、**Conversation** タブへ戻って下へスクロールします。
6. 一部の workflow が承認待ちになっているインジケーターが表示されます。
7. workflow が承認待ちの場合は、**Approve and run workflows** を選択します。

   ![workflow を承認して実行する画面](../../../_images/shared-approve-workflows.png)

8. workflow がチェックへキューに入ります。問題がなければ、単一 Astro app のプロジェクトチェックが成功します。完了まで数分かかることがあります。
9. **任意:** Codespaceでこのブランチへ切り替え、関連ゲーム機能を手動テストできます。Codespaceへ移動し、ターミナルを開いて次のコマンドを実行します（`<branch-name>` を Copilot が作成したブランチ名、例: **copilot/fix-8** に置き換えます）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前と同様に、Copilot cloud agentへ反復的に更新を依頼できます。たとえば、表示する関連ゲーム数の調整や、コメントヘッダー・TSDoc ドキュメントコメントの追加を依頼できます（この Issue はカスタム指示の更新**前**に割り当てられていた点に注意してください）。前と同様に、**Conversation** タブへコメントを追加すると Copilot が検出し、新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、カスタムアクセシビリティエージェントで実装されたアクセシビリティ機能を確認します。この PRには、演習 3で割り当てたハイコントラストモードと、演習 4で mission controlから依頼したライトモードが含まれます。

1. github.com のリポジトリへ戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** またはそれに近いタイトルの PRを選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、プルリクエストには **[WIP]** フラグが表示されます。その場合は Copilot の完了を待ちます。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注目します。
   - モード切り替え用のトグル UIコンポーネント。
   - ユーザー設定を保持する local storage の使用。
   - ハイコントラストモードとライトモードの CSS またはスタイル変更。
   - アクセシビリティ属性（ARIAラベル、キーボードナビゲーションなど）。
   - モード切り替えを管理する JavaScript/TypeScript コード。

6. 更新内容を確認し問題がない場合は、**Conversation** タブへ戻って下へスクロールします。
7. 一部の workflow が承認待ちになっているインジケーターが表示されます。
8. workflow が承認待ちの場合は、**Approve and run workflows** を選択します。

   ![workflow を承認して実行する画面](../../../_images/shared-approve-workflows.png)

9. workflow がチェックへキューに入ります。問題がなければ、単一 Astro app のプロジェクトチェックが成功します。完了まで数分かかることがあります。
10. **任意:** Codespaceでこのブランチへ切り替え、アクセシビリティ機能を手動テストできます。Codespaceへ移動し、ターミナルを開いて次のコマンドを実行します（`<branch-name>` を Copilot が作成したブランチ名に置き換えます）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリケーションを起動し、ブラウザーでハイコントラストモードとライトモードの切り替えをテストし、期待どおり動作し、ページ更新後も設定が保持されることを確認します。

カスタムアクセシビリティエージェントがアクセシビリティのベストプラクティスに沿ってこれらの機能を実装するよう Copilot を誘導したことを確認できました。アクセシビリティ上の懸念や改善点がある場合は、前の PRと同様にコメントへ **@copilot** をタグ付けして更新を依頼できます。

## 任意の演習 —委任を継続する

cloud agent は、実際のバックログ項目を引き継げるときに効果的です。リポジトリへ Issue を追加し、Copilotへ割り当てて習慣を作ってください。次のアイデアがあります。

- ゲーム詳細ページへ支援者向け興味フォームを作成する。
- ゲーム一覧ページへページネーションを実装する。
- データアクセスヘルパーへ入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンでは次のことを行いました。

- **このリポジトリに含まれるカスタム指示ファイルを確認**し、cloud agent の出力への影響を確認できました。
- **Issue を Copilot cloud agentへ割り当て**、環境準備、計画、非同期実行を確認しました。
- アクセシビリティ用の**カスタムエージェントを作成して使用**し、ハイコントラストモードとライトモード切り替えを追加しました。
- **Copilot エージェントページを mission controlとして使用**し、アクセシビリティ セッションを監視して実行中に誘導しました。
- **cloud agent のプルリクエストをレビューして反復改善**し、`@copilot` をタグ付けして変更を依頼し、workflow を承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。ほかのハーネスには、ここで実践した内容を補完する要素があります。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — VS Codeで Copilot Chat の agent mode と MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)** — ターミナルから 2つのレビュー済み変更を提供し、Plan モード、Autopilot モード、エージェント スキル、QA カスタムエージェント、Playwright MCP、Agent Merge、オプションの `/delegate`で cloud agentへ接続します。

自分のリポジトリで、次のフォローアップ案を試してください。

- リファクタリングまたはテストカバレッジ向上の Issue を cloud agentへ割り当てる。
- 別の領域向けカスタムエージェントを作成する。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilotへ割り当てる][assign-issue]
- [Copilot cloud agent セットアップ workflow のベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent ファイアウォールの設定][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
