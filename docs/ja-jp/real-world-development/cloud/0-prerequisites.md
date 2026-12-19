---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を開始する前に、必要な環境を準備します。Tailspin Toys リポジトリのコピーを作成し、指示ファイルの編集と cloud agent が生成する作業のレビューに使用できる [Codespace][codespaces] を起動します。

## ラボ用リポジトリを設定する

作成したコード用のリポジトリコピーを作成するには、[テンプレート][template-repository] からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれ、演習を進める間ずっと使用します。

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template] を開きます。
2. ラボリポジトリページの **Use this template** ボタンを選択し、自分用のリポジトリを作成します。その後、**Create a new repository** を選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一環として参加している場合は、メンターから提供された手順に従います。それ以外の場合は、GitHub Copilot にアクセスできる組織内でリポジトリを作成できます。

    ![リポジトリテンプレートの設定を入力する画面](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリのパス（**organization-or-user-name/repository-name**）をメモします。ラボの後半で使用します。

## Codespace を作成する

次に、Codespace を使ってラボの演習を完了します。

[GitHub Codespaces][codespaces] はブラウザーからコードの作成、実行、デバッグを行えるクラウド開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする完全な統合開発環境 (IDE) を提供します。

1. 新しく作成したリポジトリへ移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択する画面](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンで新しい Codespace を作成します。

    ![新しい Codespace を作成する画面](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかります。ただし、必要なサービスを手動でインストールするよりはるかに短時間です。この間、次に取り上げる GitHub Copilot のほかの機能を確認できます。

> [!CAUTION]
> 後の演習で Codespace に戻ります。今はブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] で実行できます。どちらにもスムーズな体験に必要な前提環境が含まれています。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、確認画面が表示されたら **Reopen in Container** を選択します。VS Code が Codespace が使用する同じ dev container を構築します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## まとめ

ラボリポジトリのコピーを作成しました。これから Copilot cloud agent と連携して作業する Codespace の作成も開始しました。

## 次のステップ

cloud agent が従うカスタム指示を追加します。[演習 1 - カスタム指示][next-lesson]へ進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
