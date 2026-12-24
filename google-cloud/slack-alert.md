# Cloud Monitoring の Slack の通知チャネル

## 目的

Cloud Monitoring のアラートを Slack に通知できるようにする。通知チャネルは OAuth の認可が必要で Terraform から作れないため、手で作り、リソース名を Terraform に渡す。

## 始める前に必要なもの

- Slack のワークスペースのオーナーか管理者である
- 通知先の Slack のチャンネルがある
- 対象のプロジェクトのオーナーである
- 入力する値
  - `{{プロジェクト ID}}`: アプリのリポジトリの手順書で確認する
  - `{{チャンネル名}}`: Slack で確認する
  - `{{表示名}}`: Cloud Monitoring に表示する短い名前を自分で決める

## 注意書き

- 画面の言葉は、英語の表示のものである ([公式の説明](https://docs.cloud.google.com/monitoring/support/notification-options))
- 想定結果にならないときは、表示されたエラーの原因を直して、同じ手順を実行し直す
- Slack の通知を使わないアプリは、この手順を行わず、Terraform の変数 `slack_notification_channel_id` を `""` にする

## 通知チャネルの作成

1. 通知先がプライベート チャンネルのときは、Slack でそのチャンネルにメッセージ `/invite @Google Cloud Monitoring` を送る。
   - 想定結果: 「Google Cloud Monitoring」がチャンネルに追加される
2. [Google Cloud コンソール](https://console.cloud.google.com/) で、対象のプロジェクトを選ぶ。
   - 想定結果: プロジェクトの名前が画面の上部に表示される
3. 「Alerting」の画面を開く。
   - 想定結果: 「Alerting」の画面が表示される
4. 「Edit notification channels」を押す。
   - 想定結果: 通知チャネルの一覧が表示される
5. 「Slack」の「Add New」を押す。
   - 想定結果: Slack のサインインか、認可の画面が表示される
6. 通知先のワークスペースを選ぶ。
   - 想定結果: 選んだワークスペースが表示される
7. 「Allow」を押す。
   - 想定結果: 通知チャネルの入力欄が表示される
8. 「Slack Channel Name」に `{{チャンネル名}}` を入力する。
   - 想定結果: 入力した値が表示される
9. 「Cloud Alerting Display Name」に `{{表示名}}` を入力する。
   - 想定結果: 入力した値が表示される
10. 「Send test notification」を押す。
    - 想定結果: Slack のチャンネルにテストの通知が届く
11. 通知チャネルを保存する。
    - 想定結果: 「Slack」の一覧に、作った通知チャネルが表示される

## Terraform への反映

1. 通知チャネルのリソース名を確かめる。

   ```sh
   gcloud beta monitoring channels list --project={{プロジェクト ID}}
   ```

   - 想定結果: 作った通知チャネルの `name` に、`projects/{{プロジェクト ID}}/notificationChannels/{{番号}}` の形の値が表示される
2. `terraform/environments/{{環境}}/terraform.tfvars` の `slack_notification_channel_id` に、手順 1 の値を入れて保存する。ファイルの場所が違うアプリは、アプリのリポジトリの手順書で確認する。
   - 想定結果: `slack_notification_channel_id` が手順 1 の値になっている
3. [Terraform の初回適用と反映](terraform.md) の「init と apply」で適用する。
   - 想定結果: `Apply complete!` と表示される
