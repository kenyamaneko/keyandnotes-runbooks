# Cloud Run のジョブの手動の実行とログの確認

## 目的

Cloud Run のジョブを手で実行し、ジョブのログを確かめる。

## 始める前に必要なもの

- `gcloud` にログインしていて、対象のプロジェクトのオーナーである ([Google Cloud のプロジェクトの準備](project.md) の「gcloud のログインと ADC」)
- 入力する値
  - `{{プロジェクト ID}}`、`{{ジョブ名}}`: アプリのリポジトリの手順書で確認する

## 注意書き

- ジョブを実行すると、ジョブの処理が実際に行われる。実行してよいかを、アプリのリポジトリの手順書で確認する
- 想定結果にならないときは、「ジョブのログの確認」で原因を確かめる

## ジョブの手動の実行

完了を待たずに次の作業をするときは、`--wait` を付けない。

1. ジョブを実行する。

   ```sh
   gcloud run jobs execute {{ジョブ名}} --project {{プロジェクト ID}} --region asia-northeast1 --wait
   ```

   - 想定結果: 実行が成功した旨が表示される。`--wait` を付けないときは、実行を開始した旨が表示される

## ジョブのログの確認

1. [Google Cloud コンソール](https://console.cloud.google.com/) の「Logs Explorer」(`https://console.cloud.google.com/logs/query`) を開いて、プロジェクト `{{プロジェクト ID}}` を選ぶ。
   - 想定結果: クエリの入力欄が表示される
2. クエリの入力欄に、次のクエリを入力する。

   ```
   resource.type="cloud_run_job"
   resource.labels.job_name="{{ジョブ名}}"
   ```

   - 想定結果: 入力した内容が表示される
3. 「Run query」を押す。
   - 想定結果: ジョブのログが表示される
