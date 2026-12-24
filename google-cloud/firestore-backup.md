# Firestore のバックアップと復旧

## 目的

Firestore のデータを Cloud Storage に手動で export し、export した内容から復旧する。データの移行や import のように、データを壊しうる操作の前には、必ず export する。

## 始める前に必要なもの

- `gcloud` にログインしていて、対象のプロジェクトのオーナーである ([Google Cloud のプロジェクトの準備](project.md) の「gcloud のログインと ADC」)
- プロジェクトで課金が有効になっている ([公式の説明](https://docs.cloud.google.com/firestore/docs/manage-data/export-import))
- 入力する値
  - `{{プロジェクト ID}}`、`{{バケット名}}` (export 先): アプリのリポジトリの手順書で確認する
  - `{{Firestore のロケーション}}`: `gcloud firestore databases list --project {{プロジェクト ID}}` の `locationId` で確認する
  - `{{バックアップのタイムスタンプ}}`: 「復旧 (import)」の手順 2 の一覧で確認する

## 注意書き

- export は、ある時点の厳密なスナップショットではない。export している間に書き込んだデータは、含まれることも含まれないこともある
- import は同じドキュメントを上書きし、元に戻せない。復旧に失敗したときに戻れるように、import の前に現在の状態を export する
- import は、export の後に作ったドキュメントを削除しない。export の時点へ完全に戻すときは、それより後に作ったドキュメントを特定して、手で削除する
- 別のプロジェクトのバケットへ export するときは、Firestore のサービス エージェントに、バケットへの書き込みの権限が要る
- 想定結果にならないときは、表示されたエラーの原因を直して、同じ手順を実行し直す

## export 先のバケットの作成

初回だけ行う。バケットは、Firestore と同じロケーションに作る。

1. バケットを作る。

   ```sh
   gcloud storage buckets create gs://{{バケット名}} \
     --project={{プロジェクト ID}} --location={{Firestore のロケーション}} \
     --uniform-bucket-level-access --public-access-prevention
   ```

   - 想定結果: `Creating gs://{{バケット名}}/...` と表示される

## バックアップ (export)

1. すべてのコレクションを export する。

   ```sh
   gcloud firestore export \
     "gs://{{バケット名}}/$(date +%Y%m%d-%H%M%S)" \
     --project={{プロジェクト ID}}
   ```

   - 想定結果: エラーが表示されずに終わる
2. export できたことを確かめる。

   ```sh
   gcloud storage ls gs://{{バケット名}}/
   ```

   - 想定結果: 実行した日時の名前のフォルダが表示される

## 復旧 (import)

1. 「バックアップ (export)」の手順を行い、現在の状態を export する。
   - 想定結果: 現在の日時の名前のフォルダができる
2. 復旧に使う export を選ぶ。

   ```sh
   gcloud storage ls gs://{{バケット名}}/
   ```

   - 想定結果: export の日時の名前のフォルダが一覧に表示される
3. import する。

   ```sh
   gcloud firestore import \
     "gs://{{バケット名}}/{{バックアップのタイムスタンプ}}" \
     --project={{プロジェクト ID}}
   ```

   - 想定結果: エラーが表示されずに終わる
4. アプリにログインして、データを確かめる。
   - 想定結果: 画面に、export の時点の内容が表示される
