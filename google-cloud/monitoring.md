# Google Cloud の調査と Cloud Run の環境変数の一時的な変更

## 目的

アラートや不具合のときに、ダッシュボード、エラーログ、サービスのログ、費用を確かめる。認証が必要な Cloud Run のサービスは、自分の ID トークンを付けて呼んで確かめる。必要なときは、Cloud Run の環境変数を一時的に変える。

## 始める前に必要なもの

- `gcloud` にログインしていて、対象のプロジェクトのオーナーである ([Google Cloud のプロジェクトの準備](project.md) の「gcloud のログインと ADC」)
- 費用を確かめるときは、請求先アカウントの費用を見る権限
- 入力する値
  - `{{プロジェクト ID}}`、`{{サービス名}}`、`{{ダッシュボード名}}`、`{{環境変数の名前}}`: アプリのリポジトリの手順書で確認する
  - `{{値}}`: 変えた後の値を自分で決める
  - `{{サービスの URL}}`: 「認証が必要な Cloud Run のサービスの呼び出し」の手順 1 で表示する
  - `{{パス}}`: 呼び出すパス。アプリのリポジトリの手順書で確認する

## 注意書き

- 環境変数を変えると、新しいリビジョンができる。次のデプロイが同じ環境変数を指定するアプリでは、デプロイでその値に戻る
- トラフィックをリビジョンに固定している間は、環境変数を変えても、新しいリビジョンにトラフィックが移らない ([本番の切り戻しと緊急停止](rollback.md))
- 画面の言葉は、英語の表示のものである
- 想定結果にならないときは、表示されたエラーの原因を直して、同じ手順を実行し直す

## ダッシュボードの確認

画面の言葉は、[公式の説明](https://docs.cloud.google.com/monitoring/charts/dashboards) のものである。

1. [Google Cloud コンソール](https://console.cloud.google.com/) で、プロジェクト `{{プロジェクト ID}}` を選ぶ。
   - 想定結果: プロジェクトの名前が画面の上部に表示される
2. Monitoring の「Dashboards」の画面を開く。
   - 想定結果: ダッシュボードの一覧が表示される
3. 一覧の `{{ダッシュボード名}}` を選ぶ。
   - 想定結果: ダッシュボードのグラフが表示される

## エラーログの確認

1. 直近 1 時間の Cloud Run のエラーログを表示する。

   ```sh
   gcloud logging read 'resource.type="cloud_run_revision" AND resource.labels.service_name="{{サービス名}}" AND severity>=ERROR' \
     --project {{プロジェクト ID}} --freshness=1h --limit 20
   ```

   - 想定結果: 該当するログが、新しい順に表示される。該当がないときは、ログは表示されない

## 費用の確認

画面の言葉は、[公式の説明](https://docs.cloud.google.com/billing/docs/how-to/reports) のものである。

1. [Google Cloud コンソール](https://console.cloud.google.com/) で、プロジェクトの請求先アカウントの「Billing」を開く。
   - 想定結果: 請求先アカウントの画面が表示される
2. 「Reports」を開く。
   - 想定結果: 今月の費用が、サービスごとに表示される

## 環境変数の一時的な変更

1. 環境変数を変える。

   ```sh
   gcloud run services update {{サービス名}} \
     --region asia-northeast1 --project {{プロジェクト ID}} \
     --update-env-vars "{{環境変数の名前}}={{値}}"
   ```

   - 想定結果: `has been deployed` を含む行が表示される
2. 変えた値を確かめる。

   ```sh
   gcloud run services describe {{サービス名}} \
     --region asia-northeast1 --project {{プロジェクト ID}} \
     --format yaml | grep -A1 'name: {{環境変数の名前}}'
   ```

   - 想定結果: `value` が `{{値}}` になっている

## サービスのログの確認

1. Cloud Run のサービスの直近のログを表示する。

   ```sh
   gcloud run services logs read {{サービス名}} --region asia-northeast1 --project {{プロジェクト ID}} --limit 50
   ```

   - 想定結果: ログの行が表示される

## 認証が必要な Cloud Run のサービスの呼び出し

認証なしの呼び出しを受け付けないサービスを、自分の ID トークンを付けて呼ぶ。

1. サービスの URL を表示する。

   ```sh
   gcloud run services describe {{サービス名}} --region asia-northeast1 --project {{プロジェクト ID}} --format 'value(status.url)'
   ```

   - 想定結果: `https://` で始まる URL が表示される
2. ID トークンを付けて呼ぶ。

   ```sh
   curl -H "Authorization: Bearer $(gcloud auth print-identity-token)" {{サービスの URL}}{{パス}}
   ```

   - 想定結果: サービスの応答が表示される
