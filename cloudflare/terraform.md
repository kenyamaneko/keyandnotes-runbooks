# Cloudflare の Terraform の状態ファイルと適用

## 目的

R2 に Terraform の状態ファイル用のバケットを作り、Terraform で Cloudflare のリソースを作る。

## 始める前に必要なもの

- Cloudflare のアカウント
- R2 を有効にしてある ([Cloudflare の API トークンの発行](../services/cloudflare-api-token.md) の「R2 を有効にしていないとき」)
- Terraform (バージョンはアプリのリポジトリの手順書で確認する)
- アプリのリポジトリをクローンしてあり、`wrangler` を使うフォルダの依存パッケージを入れてある
- Terraform の backend が R2 を S3 互換の backend として使い、エンドポイントを環境変数で受け取るアプリである
- 入力する値
  - `{{wrangler のフォルダ}}`、`{{状態ファイル用のバケット名}}`、`{{Terraform のフォルダ}}`: アプリのリポジトリの手順書で確認する。フォルダは、リポジトリのルートから見た場所である
  - `{{アカウント ID}}`: [Cloudflare の API トークンの発行](../services/cloudflare-api-token.md) の「アカウント ID の確認」で確認する
  - `{{Access Key ID}}`、`{{Secret Access Key}}`: [Cloudflare の API トークンの発行](../services/cloudflare-api-token.md) の「R2 の API トークンの発行」で発行する
  - `{{API トークン}}`: [Cloudflare の API トークンの発行](../services/cloudflare-api-token.md) の「API トークンの発行」で発行する。権限は、アプリのリポジトリの手順書で確認する

## 注意書き

- コマンドは、リポジトリのルートで実行する。環境変数を使うコマンドは、環境変数を設定した同じターミナルで実行する
- `terraform apply` は実物のリソースを作り、変える。表示された計画に意図しない変更や削除があるときは、`yes` を入力せず中止する
- 想定結果にならないときは、表示されたエラーの内容に従って原因を直し、同じ操作をやり直す

## 状態ファイル用のバケットの作成

環境ごとに、初回だけ行う。先に、[wrangler の認証と Worker のシークレットの登録](worker.md) の「wrangler のログイン」を行う。

1. バケットを作る。

   ```sh
   npx --prefix {{wrangler のフォルダ}} wrangler r2 bucket create {{状態ファイル用のバケット名}}
   ```

   - 想定結果: バケットを作ったと表示される

## Terraform の初期化

環境を切り替えるたびに、環境変数を設定し直して行う。

1. 環境変数に、「Access Key ID」を設定する。

   ```sh
   export AWS_ACCESS_KEY_ID={{Access Key ID}}
   ```

   - 想定結果: 何も表示されない
2. 環境変数に、「Secret Access Key」を設定する。

   ```sh
   export AWS_SECRET_ACCESS_KEY={{Secret Access Key}}
   ```

   - 想定結果: 何も表示されない
3. 環境変数に、R2 のエンドポイントを設定する。

   ```sh
   export AWS_ENDPOINT_URL_S3=https://{{アカウント ID}}.r2.cloudflarestorage.com
   ```

   - 想定結果: 何も表示されない
4. Terraform を初期化する。

   ```sh
   terraform -chdir={{Terraform のフォルダ}} init
   ```

   - 想定結果: 「Terraform has been successfully initialized!」と表示される

## Terraform の適用

「Terraform の初期化」を行ったターミナルで行う。

1. 環境変数に、API トークンを設定する。

   ```sh
   export CLOUDFLARE_API_TOKEN={{API トークン}}
   ```

   - 想定結果: 何も表示されない
2. 適用するコマンドを実行する。アカウントの ID を `account_id` の変数で受け取らないアプリは、アプリのリポジトリの手順書のコマンドを実行する。

   ```sh
   terraform -chdir={{Terraform のフォルダ}} apply -var account_id={{アカウント ID}}
   ```

   - 想定結果: 反映の計画が表示される
3. 反映の計画を確かめる。
   - 想定結果: 計画に、意図した変更だけが表示されている
4. 承認の入力欄に `yes` を入力する。
   - 想定結果: 「Apply complete!」と、出力の値が表示される
