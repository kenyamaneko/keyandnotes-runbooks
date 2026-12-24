# Google でのログインの有効化とテストユーザーの作成

## 目的

Firebase Authentication で Google でのログインを有効にし、動作を確かめるためのユーザーを作る。

## 始める前に必要なもの

- Terraform で Firebase Authentication (Identity Platform) を有効にしてある ([Terraform の初回適用と反映](terraform.md))
- 対象のプロジェクトのオーナーである
- メールアドレスとパスワードのユーザーを作るときは、ログインの方法でメールアドレスとパスワードが有効になっている
- 入力する値
  - `{{プロジェクト ID}}`: アプリのリポジトリの手順書で確認する
  - `{{メールアドレス}}`、`{{パスワード}}`: テストユーザーのものを自分で決める。アプリのリポジトリの手順書が定めているときは、その値を使う
  - `{{User UID}}`: 「テストユーザーの作成」で作ったユーザーの行で確認する

## 注意書き

- Google でのログインは、コンソールで有効にする。クライアント シークレットを Terraform に渡すと、状態ファイルに平文で残るためである
- コンソールの画面の言葉は、英語の表示のものである ([公式の説明](https://firebase.google.com/docs/auth/web/google-signin))
- 想定結果にならないときは、表示されたエラーの原因を直して、同じ手順を実行し直す

## Google でのログインの有効化

環境ごとに行う。

1. [Firebase コンソール](https://console.firebase.google.com/) で、プロジェクト `{{プロジェクト ID}}` を開く。
   - 想定結果: プロジェクトの画面が表示される
2. 「Security」の「Authentication」を開く。
   - 想定結果: 「Sign-in method」タブがある画面が表示される
3. 「Sign-in method」タブを開く。
   - 想定結果: ログインの方法の一覧が表示される
4. 「Google」のプロバイダを追加して、有効にする。
   - 想定結果: 有効にする切り替えがオンになる
5. サポートのメールアドレスを求められたときは、選ぶ。
   - 想定結果: 選んだメールアドレスが表示される
6. 「Save」を押す。
   - 想定結果: 一覧の「Google」が有効と表示される

## テストユーザーの作成

新規登録を無効にしていない環境では、アプリの登録画面からユーザーを作ってもよい。新規登録を無効にしている環境では、次の手順で管理者が作る。コンソールからの作成は、新規登録の無効化の対象外である。

1. [Firebase コンソール](https://console.firebase.google.com/) で、プロジェクト `{{プロジェクト ID}}` を開く。
   - 想定結果: プロジェクトの画面が表示される
2. 「Security」の「Authentication」を開く。
   - 想定結果: 「Users」タブがある画面が表示される
3. 「Users」タブを開く。
   - 想定結果: ユーザーの一覧が表示される
4. 「Add user」を押す。
   - 想定結果: メールアドレスとパスワードの入力欄が表示される
5. メールアドレスの入力欄に `{{メールアドレス}}` を入力する。
   - 想定結果: 入力した値が表示される
6. パスワードの入力欄に `{{パスワード}}` を入力する。
   - 想定結果: 入力した値が表示される
7. 追加を確定する。
   - 想定結果: 一覧にユーザーが追加され、「User UID」が表示される

### メールアドレスの確認が要るアプリ

ログインにメールアドレスの確認済み (`emailVerified`) を求めるアプリでは、作ったユーザーを確認済みにする。実行する `gcloud` のアカウントに、Firebase Authentication の管理の権限が要る。

1. ユーザーを確認済みにする。

   ```sh
   curl -s -X POST \
     "https://identitytoolkit.googleapis.com/v1/projects/{{プロジェクト ID}}/accounts:update" \
     -H "Authorization: Bearer $(gcloud auth print-access-token)" \
     -H "Content-Type: application/json" \
     -d '{"localId":"{{User UID}}","emailVerified":true}'
   ```

   - 想定結果: エラーを含まない応答が表示される

テストユーザーの値をシナリオテストで使うアプリは、[GitHub の変数とシークレットの登録](../github/actions-settings.md) で登録する。
