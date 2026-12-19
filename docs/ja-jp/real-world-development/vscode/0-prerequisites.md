---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code 演習を開始する前に、必要な環境を準備します。Tailspin Toys リポジトリのコピーを作成し、作業用 [Codespace][codespaces] を起動して、エディターで GitHub Copilot Chat が動作していることを確認します。

## ラボ用リポジトリを設定する

作成するコード用のリポジトリコピーを作成するには、[テンプレート][template-repository] からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれ、演習を進める間ずっと使用します。

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template] を開きます。
2. ラボリポジトリページの **Use this template** ボタンを選択し、自分用のリポジトリを作成します。その後、**Create a new repository** を選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一環として参加している場合は、メンターから提供された手順に従います。それ以外の場合は、GitHub Copilot にアクセスできる組織内でリポジトリを作成できます。

    ![リポジトリテンプレートの設定を入力する画面](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリのパス（**organization-or-user-name/repository-name**）をメモします。ラボの後半で使用します。

> [!NOTE]
> **バックログの準備が完了しています**
>
> テンプレートからリポジトリを作成すると、GitHub Issue のバックログが自動的に作成されます。ワークショップではこの Issue を使用します。開発者自身で Issue を作成する必要はありません。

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
> このワークショップは Codespace またはローカルの [dev container][dev-containers] で実行できます。どちらにもスムーズな体験に必要な前提環境が含まれています。ローカルで実行する場合は、クローンしたリポジトリを VS Codeで開き、確認画面が表示されたら **Reopen in Container** を選択します。VS Code が Codespace が使用する同じ dev container を構築します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chat と agent mode を使用する

GitHub Copilot Chat の agent modeへアクセスするには、IDEに GitHub Copilot Chat 拡張機能をインストールします。GitHub Codespace を使用している場合は、通常すでにインストールされています。

> [!TIP]
> GitHub Copilot Chat 拡張機能がインストールされていない場合は、[Visual Studio Code Marketplace][copilot-chat-extension]からインストールできます。または VS Codeの拡張機能ビューを開き、**GitHub Copilot Chat** を検索して **Install** を選択します。

拡張機能のインストール後、有効化には GitHub アカウントでの認証が必要な場合があります。

1. Codespace に戻ります。
2. エディターの右側に Copilot Chat が表示されていない場合は、Codespace 上部の **Copilot Chat** アイコンを選択します。
3. Copilot Chat ウィンドウへ「Hello world」のようなメッセージを入力し、Enter を押します。Copilot Chat が有効になります。
4. 認証していない場合は、GitHub アカウントへのサインインを求められます。表示される手順に従って認証します。

    ![Copilot Chat 認証プロンプトの例](../../../_images/ex1-copilot-authentication.png)

5. 認証後、Copilot Chat ウィンドウが表示されます。

## まとめ

ラボリポジトリのコピーを作成しました。コード作成を開始するときに使用する Codespace の作成も開始しました。

## 次のステップ

Copilot に作業を任せます。[演習 1 - カスタム指示][next-lesson]へ進み、プロジェクトの規約を Copilotへ教えます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
