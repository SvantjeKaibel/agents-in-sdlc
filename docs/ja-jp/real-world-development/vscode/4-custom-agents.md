---
title: "演習 4 - カスタムエージェント"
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

## シナリオ

Tailspin Toys は、視覚的な能力や設定に関係なく、すべての利用者がクラウドファンディングプラットフォームへアクセスできることを目指しています。最近のフィードバックでは、現在のダークテーマは文字と背景のコントラストが不足して読みにくいという指摘があります。このアクセシビリティ課題に対応するため、デザインチームはオン・オフを切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要な要件であるため、できるだけ迅速に実装する必要があります。カスタムエージェントを使って機能を生成します。

この演習では、次のことを行います。

- 既存のアクセシビリティ カスタムエージェントを確認します。
- Copilot Chatでアクセシビリティエージェントを使用してハイコントラストモードを実装します。

## アクセシビリティ カスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに作成されています。内容を確認して、Copilot の誘導方法を理解しましょう。

Codespace に戻り、ターミナルを開いて、アクセシビリティ作業用に `main`から新しいブランチへ切り替えます（演習 3のフィルター PRとは分けて管理します）。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを持つ YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントでは、`name` と `description` を含む frontmatter が必須です。

3. 続くセクションを確認します。次の内容が含まれます。
   - アクセシブルなサイトを生成する際の主要責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と間違いの一覧。

## Copilot Chatでカスタムエージェントを使用する

VS Codeは `.github/agents` に定義されたすべてのカスタムエージェントを、Copilot Chat ビュー下部のエージェントドロップダウンに表示します。カスタムエージェントを選択すると、そのエージェントの指示とツールにスコープされたチャットセッションを開始できます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を開始する前に、Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。該当する手順で案内します。

1. まだ選択していない場合は、Chat ビューのエージェントドロップダウンから **Agent** を選択します。

   ![Chat ビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. チャットビュー下部のエージェントドロップダウンを選択します（現在のエージェントを表示し、既定では **default** です）。
3. 利用可能なエージェント一覧から **Accessibility agent** を選択します。
4. アクセシビリティエージェントへ次のプロンプトを送信します。

    ```plaintext
    サイトにハイコントラストモードを追加してください。利用者が切り替えられるハイコントラストのトグルを設置し、ブラウザーのローカルストレージを使用してページを再読み込みした後も設定を維持してください。
    ```

5. Copilot Chat が作業を開始し、コードベースを調査し、変更案を提示し、プロジェクトファイルへ編集を適用します。各編集はファイルパスと差分とともにチャット内へ表示されます。
6. 編集が適用されると、**Files changed** インジケーターが更新され、エージェントが変更した作業セットを確認できます。

> [!NOTE]
> この処理には数分かかる場合があります。Copilot はリポジトリへ実際の変更を加えます。作業中に Astroコンポーネント、CSS、関連テストなどの既存ファイルを編集します。

この進行中の作業を、次の演習でレビューして誘導します。

## まとめと次のステップ

このレッスンでは、特定タスクや領域に合わせた GitHub Copilot の専門 AI アシスタントである[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントを使うと、チームの専門知識と標準を再利用可能なエージェントへ定義し、Copilot が特定タイプの作業を効果的に実行できるようにできます。

確認した概念は次のとおりです。

- カスタムエージェントの定義方法。
- VS Codeの Copilot Chat agent modeでカスタムエージェントを使用する方法。

次は、[エージェントの作業を監視して誘導][next-lesson]し、変更をレビューしながら同じセッションへライトモード切り替えを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDEでカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの設定][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP serverで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
