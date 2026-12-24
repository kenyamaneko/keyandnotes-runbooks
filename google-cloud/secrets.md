# Secret Manager への値の登録

## 目的

Terraform が作ったシークレットに値を登録し、登録できたことを確かめる。

## 始める前に必要なもの

- Terraform がシークレットを作ってある ([Terraform の初回適用と反映](terraform.md))
- `gcloud` にログインしていて、対象のプロジェクトのオーナーである ([Google Cloud のプロジェクトの準備](project.md) の「gcloud のログインと ADC」)
- 入力する値
  - `{{プロジェクト ID}}`、`{{シークレット名}}`: アプリのリポジトリの手順書で確認する
  - `{{値}}`: 値を発行する画面で確認する (例: [Anthropic の API キーの発行](../services/anthropic-api-key.md)、[Slack のアプリの作成](../services/slack-app.md))

## 注意書き

- 値の末尾に改行を含めない。改行が含まれると認証エラーの原因になる
- コマンドがエラーを表示したら、エラーの内容に従って原因を直し、同じコマンドを実行し直す

## 値の登録

登録する値に合う操作を一つ行う。シークレットが複数あるときは、シークレットごとに繰り返す。

### 発行した値を登録する

JSON の値は、JSON 全体を `{{値}}` に入れる。

1. 値を登録する。

   ```sh
   printf '%s' '{{値}}' | gcloud secrets versions add {{シークレット名}} --project {{プロジェクト ID}} --data-file=-
   ```

   - 想定結果: `Created version [{{番号}}] of the secret [{{シークレット名}}].` と表示される

### 乱数の鍵を登録する

1. 乱数を作って登録する。

   ```sh
   openssl rand -base64 48 | tr -d '\n' | gcloud secrets versions add {{シークレット名}} --project {{プロジェクト ID}} --data-file=-
   ```

   - 想定結果: `Created version [{{番号}}] of the secret [{{シークレット名}}].` と表示される

## 値の確認

1. シークレットにバージョンがあることを確かめる。

   ```sh
   gcloud secrets versions list {{シークレット名}} --project {{プロジェクト ID}}
   ```

   - 想定結果: `STATE` が `enabled` の行が表示される
2. 登録した値そのものを確かめる必要があるときは、値を表示する。

   ```sh
   gcloud secrets versions access latest --secret={{シークレット名}} --project={{プロジェクト ID}}
   ```

   - 想定結果: 登録した値が表示される
