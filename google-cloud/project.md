# Google Cloud のプロジェクトの準備

## 目的

アプリが使う Google Cloud のプロジェクトを作り、請求先アカウントを紐づけて、手元のマシンから操作できるようにする。

## 始める前に必要なもの

- Google アカウントと、Cloud Billing の請求先アカウント
- 請求先アカウントをプロジェクトに紐づける権限。必要なロールは [公式の説明](https://docs.cloud.google.com/billing/docs/how-to/modify-project) で確認する
- [Google Cloud CLI (`gcloud`)](https://docs.cloud.google.com/sdk/docs/install)
- 入力する値
  - `{{プロジェクト ID}}` と `{{プロジェクト名}}`: アプリのリポジトリの手順書で確認する。環境ごとにプロジェクトを分けるアプリは、環境ごとの値を使う
  - `{{請求先アカウント ID}}`: 「課金の紐付け」の手順 1 の一覧で確認する

## 注意書き

- コマンドはターミナルで、どのフォルダで実行してもよい
- コマンドがエラーを表示したら、エラーの内容に従って原因を直し、同じコマンドを実行し直す
- プロジェクト ID は、作成した後に変えられない。削除したプロジェクトの ID は、もう一度使えない
- プロジェクト ID は、小文字・数字・ハイフンの 6 から 30 文字で、英字で始め、ハイフンで終えない ([公式の説明](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects))
- プロジェクトの数が上限に達している間は、プロジェクトを作れない
- アプリのリポジトリの手順書が既存のプロジェクトを使うと定めているときは、「プロジェクトの作成」と「課金の紐付け」を行わない

## gcloud のログインと ADC

1. `gcloud` にログインする。

   ```sh
   gcloud auth login
   ```

   - 想定結果: ブラウザで認証した後、`You are now logged in as [{{アカウント}}].` と表示される
2. Terraform などがユーザーの認証情報で操作できるように、アプリケーションのデフォルト認証情報 (ADC) を作る。

   ```sh
   gcloud auth application-default login
   ```

   - 想定結果: ブラウザで認証した後、`Credentials saved to file:` で始まる行が表示される

## プロジェクトの作成

環境ごとにプロジェクトを分けるアプリは、環境ごとに繰り返す。

1. プロジェクトを作る。

   ```sh
   gcloud projects create {{プロジェクト ID}} --name="{{プロジェクト名}}"
   ```

   - 想定結果: エラーが表示されずに終わる
2. プロジェクトの状態を確かめる。

   ```sh
   gcloud projects describe {{プロジェクト ID}} --format='value(lifecycleState)'
   ```

   - 想定結果: `ACTIVE` と表示される

## 課金の紐付け

1. 請求先アカウントを一覧にする。

   ```sh
   gcloud billing accounts list
   ```

   - 想定結果: 使う請求先アカウントの行に、`0X0X0X-0X0X0X-0X0X0X` の形の ID が表示される
2. 請求先アカウントをプロジェクトに紐づける。

   ```sh
   gcloud billing projects link {{プロジェクト ID}} --billing-account={{請求先アカウント ID}}
   ```

   - 想定結果: エラーが表示されずに終わる
3. 紐づけを確かめる。

   ```sh
   gcloud beta billing projects describe {{プロジェクト ID}}
   ```

   - 想定結果: `billingEnabled: true` が表示される

## API の有効化

Terraform が使う二つの API を、手で有効にする。Terraform が最初に読むプロジェクトの情報の取得に必要なためである。ほかの API は Terraform が有効にする。リポジトリに `bootstrap` のフォルダがあるアプリは、この節を行わず、[Terraform の初回適用と反映](terraform.md) の「状態ファイル用バケットの作成」で有効にする。

1. API を有効にする。

   ```sh
   gcloud services enable cloudresourcemanager.googleapis.com serviceusage.googleapis.com --project={{プロジェクト ID}}
   ```

   - 想定結果: エラーが表示されずに終わる。新しく有効にした API があるときは、`finished successfully.` で終わる行が表示される
