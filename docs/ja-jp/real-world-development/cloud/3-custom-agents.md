---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定タスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルでエージェントを定義し、特定の作業を効果的に実行するための集中した指示、ベストプラクティス、コーディングパターン、ドメイン固有の知識を Copilotへ提供できます。チームは専門知識を再利用可能なエージェントとして定義できます。例えば、[WCAG][wcag]準拠を強制するアクセシビリティエージェント、安全なコーディングを徹底するセキュリティエージェント、一貫したテストパターンを維持するテストエージェントなどがあります。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダーまたはグローバルな `~/.copilot/agents` に Markdown ファイルで定義します。各ファイルには少なくとも `name` と `description` を持つ YAML frontmatter と、エージェントの動作、専門性、指示を定義する Markdown プロンプトがあります。

### カスタムエージェントとエージェント スキルの比較

カスタムエージェントと[エージェント スキル][agent-skills-concept]には論理的な重複があります。どちらも主に Markdown ファイルで定義され、AI に操作方法を伝えます。分けるとすると、**カスタムエージェント**は作業者、**スキル**はツールです。

カスタムエージェントには独立したコンテキストウィンドウがあり、作業の一環としてスキル（またはほかのエージェント）を調整できます。このラボでは、アクセシビリティ カスタムエージェントがサイトをアクセシビリティガイドラインに照合して更新します。その作業で、プルリクエスト workflow スキルやテスト実行・管理スキルなどを呼び出せます。

> [!NOTE]
> カスタムエージェントの作成方法に唯一の正解はありません。AI と同様に、テストと反復を通じて環境とシナリオに適した方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

カスタムエージェントで次の内容を確認します。

- カスタムエージェントの定義方法。
- カスタムエージェントへタスクを割り当てる方法。

## シナリオ

Tailspin Toys は、視覚的な能力や設定に関係なく、すべての利用者がクラウドファンディングプラットフォームへアクセスできることを目指しています。最近のフィードバックでは、現在のダークテーマは文字と背景のコントラストが不足して読みにくいという指摘があります。このアクセシビリティ課題に対応するため、デザインチームはオン・オフを切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要な要件であるため、できるだけ迅速に実装する必要があります。カスタムエージェントを使って機能を生成します。

## アクセシビリティ カスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに作成されています。内容を確認して、Copilot の誘導方法を理解しましょう。

Codespace に戻り、アクセシビリティ カスタムエージェントのファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを持つ YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントでは、`name` と `description` を含む frontmatter が必須です。

3. 続くセクションを確認します。次の内容が含まれます。
   - アクセシブルなサイトを生成する際の主要責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と間違いの一覧。

## Issue を作成して割り当てる

Mission control は、環境内のすべてのエージェントを操作する中央画面です。Copilot cloud agentへタスクを割り当て、タスクを監視し、作業を切り替えたり追加ガイダンスを提供できます。まず、ハイコントラストモードを作成するタスクを割り当てます。

1. リポジトリへ移動します。
2. Issues タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Add high contrast mode to website` を設定します。
6. **Description** に次を設定します。

    ```plaintext
    サイトにハイコントラストモードを追加する必要があります。利用者が切り替えられるハイコントラストのトグルを設置し、ブラウザーのローカルストレージに設定を保存してください。
    ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。
9. カスタムエージェント一覧から **Accessibility agent** を選択します。

    ![カスタムエージェントとアクセシビリティを強調した cloud agent 割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクへ着手します。

## まとめと次のステップ

このレッスンでは、特定タスクや領域に合わせた GitHub Copilot の専門 AI アシスタントである[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントを使うと、チームの専門知識と標準を再利用可能なエージェントへ定義し、Copilot が特定タイプの作業を効果的に実行できるようにできます。

確認した概念は次のとおりです。

- カスタムエージェントの定義方法。
- タスクをカスタムエージェントへ割り当てる方法。

Copilot がハイコントラストモードを実装している間、mission control の[エージェント セッションの監視と誘導][next-lesson]へ進みます。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使用する準備][org-custom-agents]
- [Enterprise でカスタムエージェントを使用する準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
