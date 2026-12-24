# GitHub の変数とシークレットの登録

## 目的

GitHub Actions のワークフローが使う Environments、変数、シークレットを登録する。

## 始める前に必要なもの

- 対象のリポジトリの管理者である
- Google Cloud との連携の値を登録するときは、Terraform を適用してあり ([Terraform の初回適用と反映](../google-cloud/terraform.md))、`gcloud` にログインしている
- 入力する値
  - `{{環境}}`、`{{変数の名前}}`、`{{シークレットの名前}}`: アプリのリポジトリの手順書とワークフローで確認する
  - `{{値}}`、`{{シークレットの値}}`: アプリのリポジトリの手順書が定める取得元で確認する
  - `{{出力の名前}}`、`{{プロジェクト ID}}`、`{{サービス名}}`: アプリのリポジトリの手順書で確認する
  - `{{アプリ ID}}`: Terraform の出力の `firebase_app_id` で確認する

## 注意書き

- ワークフローが `vars.` で読む値は変数に、`secrets.` で読む値はシークレットに登録する
- Google Cloud との連携の値 (Workload Identity のプロバイダーとサービス アカウント) と Firebase のウェブの設定は、公開してよい値と識別子なので、変数に登録する。パスワード、API のトークン、シークレット キーは、シークレットに登録する
- PR のブランチから Terraform の plan を実行するアプリは、Environments の「Deployment branches」を制限せず (PR のブランチから実行するため)、`prod` に「Required reviewers」を設定しない (PR の plan が承認待ちで止まるため)
- 想定結果にならないときは、表示されたエラーの原因を直して、同じ手順を実行し直す

## Environments の作成

ワークフローが Environment を使うアプリで、環境ごとに行う。

1. GitHub のリポジトリで、「Settings」の「Environments」を開く。
   - 想定結果: 「Environments」の画面が開く
2. 「New environment」を押す。
   - 想定結果: 環境の名前を入力する画面が開く
3. 環境の名前に `{{環境}}` を入力する。
   - 想定結果: 環境の名前が `{{環境}}` になっている
4. 「Configure environment」を押す。
   - 想定結果: `{{環境}}` の環境の設定画面が開く

## 環境の設定の画面を開く

1. GitHub のリポジトリの「Settings」タブを開く。
   - 想定結果: 設定の画面が表示される
2. 左の一覧の「Environments」を押す。
   - 想定結果: 環境の一覧が表示される
3. 対象の環境の名前を押す。
   - 想定結果: 環境の設定の画面が表示される

## 変数の登録

Environment の変数を登録する。「環境の設定の画面を開く」を行ってから、変数ごとに次の手順を繰り返す。

1. 「Environment variables」の「Add environment variable」を押す。
   - 想定結果: 変数の名前と値の入力欄が表示される
2. 「Name」に `{{変数の名前}}` を入力する。
   - 想定結果: 入力した名前が表示される
3. 「Value」に `{{値}}` を入力する。
   - 想定結果: 入力した値が表示される
4. 「Add variable」を押す。
   - 想定結果: 変数の一覧に追加される

## シークレットの登録

Environment のシークレットを登録する。「環境の設定の画面を開く」を行ってから、シークレットごとに次の手順を繰り返す。

1. 「Environment secrets」の「Add environment secret」を押す。
   - 想定結果: シークレットの名前と値を入力する画面が開く
2. 「Name」に `{{シークレットの名前}}` を入力する。
   - 想定結果: 「Name」が `{{シークレットの名前}}` になっている
3. 「Secret」に `{{シークレットの値}}` を入力する。
   - 想定結果: 「Secret」に値が入力されている
4. 「Add secret」を押す。
   - 想定結果: 「Environment secrets」に `{{シークレットの名前}}` が表示される

## リポジトリの変数の登録

ワークフローが Environment を使わないアプリでは、リポジトリに登録する。変数ごとに手順 3 から 7 を繰り返す。

1. GitHub のリポジトリの「Settings」タブを開く。
   - 想定結果: 設定の画面が表示される
2. 左の一覧の「Secrets and variables」の「Actions」を開く。
   - 想定結果: 「Secrets」タブと「Variables」タブがある画面が表示される
3. 「Variables」タブを開く。
   - 想定結果: リポジトリの変数の一覧が表示される
4. 「New repository variable」を押す。
   - 想定結果: 名前と値の入力欄が表示される
5. 「Name」に `{{変数の名前}}` を入力する。
   - 想定結果: 入力した名前が表示される
6. 「Value」に `{{値}}` を入力する。
   - 想定結果: 入力した値が表示される
7. 「Add variable」を押す。
   - 想定結果: 変数の一覧に追加される

## リポジトリのシークレットの登録

ワークフローが Environment を使わないアプリでは、リポジトリに登録する。「リポジトリの変数の登録」の手順 1 と 2 を行ってから、シークレットごとに次の手順を繰り返す。

1. 「Secrets」タブを開く。
   - 想定結果: リポジトリのシークレットの一覧が表示される
2. 「New repository secret」を押す。
   - 想定結果: 名前と値の入力欄が表示される
3. 「Name」に `{{シークレットの名前}}` を入力する。
   - 想定結果: 入力した名前が表示される
4. 「Secret」に `{{シークレットの値}}` を入力する。
   - 想定結果: 値が入力されている
5. 「Add secret」を押す。
   - 想定結果: 一覧に名前が表示される

## Google Cloud との連携の値

変数の名前は、アプリのワークフローが読む名前に合わせる。次の表は、よく使う名前と、値を得る Terraform の出力の名前である。

| 変数の名前 | 値 |
|---|---|
| `WIF_PROVIDER` | 出力の `wif_provider` |
| `WIF_SERVICE_ACCOUNT` | 出力の `wif_service_account` |
| `TERRAFORM_PLAN_SERVICE_ACCOUNT` | 出力の `terraform_plan_service_account` |
| `GOOGLE_CLOUD_PROJECT_ID` | `{{プロジェクト ID}}` |

### Terraform の出力があるとき

1. Terraform のフォルダに移動し、対象の環境で初期化してある状態にする ([Terraform の初回適用と反映](../google-cloud/terraform.md) の「init と apply」の手順 1 から 3)。
   - 想定結果: `Terraform has been successfully initialized!` と表示される
2. 出力の値を表示する。変数ごとに繰り返す。

   ```sh
   terraform output -raw {{出力の名前}}
   ```

   - 想定結果: 値が表示される

### Terraform の出力がないとき

1. プロジェクト番号を表示する。

   ```sh
   gcloud projects describe {{プロジェクト ID}} --format='value(projectNumber)'
   ```

   - 想定結果: 数字が表示される
2. Workload Identity のプロバイダーの値を、`projects/{{プロジェクト番号}}/locations/global/workloadIdentityPools/{{プールの ID}}/providers/{{プロバイダーの ID}}` の形で組み立てる。プールとプロバイダーの ID は、アプリのリポジトリの手順書か Terraform のファイルで確認する。
   - 想定結果: プロジェクト番号と二つの ID を含む値ができる
3. サービス アカウントの値を、`{{サービス アカウントの名前}}@{{プロジェクト ID}}.iam.gserviceaccount.com` の形で組み立てる。名前は、アプリのリポジトリの手順書か Terraform のファイルで確認する。
   - 想定結果: メールアドレスの形の値ができる

## Firebase のウェブの設定と URL の値

ウェブの画面を Firebase Hosting で配信し、ビルドに Firebase の設定を渡すアプリで行う。

1. Firebase のウェブアプリの API キーを表示する。Terraform のフォルダで実行する。

   ```sh
   terraform output -raw firebase_api_key
   ```

   - 想定結果: API キーが表示される
2. Firebase の CLI を使えるフォルダに移動する。フォルダは、アプリのリポジトリの手順書で確認する。

   ```sh
   cd {{Firebase の CLI を使うフォルダ}}
   ```

   - 想定結果: 何も表示されない
3. Firebase にログインする。

   ```sh
   npx firebase login
   ```

   - 想定結果: ブラウザで認証した後、ログインに成功したと表示される。ログイン済みのときは、そのアカウントが表示される
4. Firebase のウェブアプリの設定を表示する。アプリ ID は、`terraform apply` の出力の `firebase_app_id` である。

   ```sh
   npx firebase apps:sdkconfig WEB {{アプリ ID}} --project {{プロジェクト ID}}
   ```

   - 想定結果: `projectId`・`authDomain`・`storageBucket` を含む設定が表示される
5. backend の URL を表示する。Cloud Run のサービスがまだ無いときは、最初のデプロイの後に行う。

   ```sh
   gcloud run services describe {{サービス名}} --region asia-northeast1 --project {{プロジェクト ID}} --format 'value(status.url)'
   ```

   - 想定結果: `https://` で始まる URL が表示される

| 変数の名前 | 値 |
|---|---|
| `FIREBASE_APP_ID` | 出力の `firebase_app_id` |
| `FIREBASE_MESSAGING_SENDER_ID` | 出力の `firebase_messaging_sender_id` |
| `FIREBASE_API_KEY` | 手順 1 の API キー |
| `FIREBASE_PROJECT_ID` | 手順 4 の `projectId` |
| `FIREBASE_AUTH_DOMAIN` | 手順 4 の `authDomain` |
| `FIREBASE_STORAGE_BUCKET` | 手順 4 の `storageBucket` |
| `FRONTEND_URL` | 環境の tfvars の `frontend_url` と同じ値。tfvars に無いアプリは、公開する画面の URL |
| `API_BASE_URL` | 手順 5 の URL |

表の値は、「変数の登録」か「リポジトリの変数の登録」の手順で登録する。
