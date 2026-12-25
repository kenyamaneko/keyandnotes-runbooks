# 本番の切り戻しと緊急停止

## 目的

本番にリリースした後の不具合に対して Cloud Run と Firebase Hosting を前のバージョンに戻す。サービス全体の公開を急いで止めるときは、「公開の緊急停止と解除」を行う。

## 始める前に必要なもの

- `gcloud` にログインしていて、対象のプロジェクトのオーナーである ([Google Cloud のプロジェクトの準備](project.md) の「gcloud のログインと ADC」)
- Firebase Hosting を操作するときは、`npx firebase-tools login` でログインしてある
- アプリのリポジトリをクローンしてあり、`gh` で GitHub にログインしている
- 入力する値
  - `{{プロジェクト ID}}`、`{{サービス名}}`、`{{サイト ID}}`: アプリのリポジトリの手順書で確認する
  - `{{リビジョン名}}`: 「Cloud Run の切り戻し」の手順 1 の一覧で確認する
  - `{{バージョン ID}}`: Firebase コンソールの Hosting のリリース履歴で確認する
  - `{{ヘルスチェックのパス}}`: アプリのリポジトリの手順書で確認する
  - `{{backend の URL}}`: 「切り戻し後の確認」の手順 1 で確認する
  - `{{問題のコミット}}`、`{{戻すバージョンタグ}}`: GitHub のコミットとタグの一覧で確認する

## 注意書き

- 原則として、修正を新しいバージョンで出す。Cloud Run や Firebase Hosting の切り戻しは、修正の目処が立たないままユーザーへの影響が続いているときや、CI が壊れているときの一時対応にする
- API の互換を「backend が frontend と同じか新しい」向きにだけ保証するアプリでは、切り戻し先より後のリリースに API の変更があるとき、frontend も対になるバージョンに戻す
- `--to-revisions` で切り戻すと、以後のデプロイで新しいリビジョンが作られても、トラフィックは移らない。恒久的な修正をリリースした後に、「切り戻し状態の解消」を行う
- 緊急停止をしている間は、本番デプロイのワークフローを実行しない。ワークフローが frontend をデプロイし直し、backend に公開の権限を付けるワークフローでは公開アクセスも戻るため、停止が解除される
- backend の公開の権限を Terraform で管理しているアプリでは、緊急停止をしている間は `terraform apply` も実行しない
- 手動で切り戻した後は、デプロイのワークフローのスモークテストが走らない
- 想定結果にならないときは、表示されたエラーの原因を直して、同じ手順を実行し直す

## 修正を新しいバージョンで出す

1. [変更の Pull Request とマージ](../github/pull-request.md)の「作業用のブランチの作成」を行う。
   - 想定結果: 作業用のブランチに切り替わる
2. 問題のコミットを打ち消すコミットを作る。

   ```sh
   git revert {{問題のコミット}}
   ```

   - 想定結果: コミットメッセージを編集する画面が開く
3. コミットメッセージを保存して閉じる。
   - 想定結果: 打ち消しのコミットができる
4. [変更の Pull Request とマージ](../github/pull-request.md)の「Pull Request の作成とマージ」を行う。
   - 想定結果: Pull Request がマージ済みになる
5. dev に反映した内容を確かめる。
   - 想定結果: 問題が直っている
6. [バージョンタグと本番デプロイ](../github/release.md) の「本番デプロイのワークフローの実行」を、バージョンアップの種類を `patch` にして行う。
   - 想定結果: 本番デプロイのすべてのジョブが成功する

## Cloud Run の切り戻し

ビルドをせず、トラフィックの向き先だけを切り替える。

1. 戻し先のリビジョンを確かめる。

   ```sh
   gcloud run revisions list --service {{サービス名}} \
     --region asia-northeast1 --project {{プロジェクト ID}}
   ```

   - 想定結果: リビジョンの一覧が表示される
2. トラフィックを戻し先のリビジョンに切り替える。

   ```sh
   gcloud run services update-traffic {{サービス名}} \
     --region asia-northeast1 --project {{プロジェクト ID}} \
     --to-revisions {{リビジョン名}}=100
   ```

   - 想定結果: エラーが表示されずに終わる
3. 「切り戻し後の確認」を行う。
   - 想定結果: 戻し先のリビジョンが 100% のトラフィックを受けている

## Firebase Hosting の切り戻し

Firebase コンソールか CLI のどちらかで戻す。

### Firebase コンソールで戻す

画面の言葉は、英語の表示のものである ([公式の説明](https://firebase.google.com/docs/hosting/manage-hosting-resources))。

1. [Firebase コンソール](https://console.firebase.google.com/) で、対象のプロジェクトを開く。
   - 想定結果: プロジェクトの画面が表示される
2. 「Hosting & Serverless」の「Hosting」を開く。
   - 想定結果: 対象のサイトの「Release history」の表が表示される
3. 戻し先のリリースの行にマウスを合わせ、メニューのアイコンを押す。
   - 想定結果: メニューが表示される
4. 「Roll back」を押す。
   - 想定結果: 確認が表示される
5. 確認を確定する。
   - 想定結果: 「Release history」の一番上が、戻し先のバージョンの新しいリリースになる

### CLI で戻す

1. 戻し先のバージョンを、本番のチャネルに複製する。

   ```sh
   npx firebase-tools hosting:clone {{サイト ID}}:@{{バージョン ID}} {{サイト ID}}:live
   ```

   - 想定結果: エラーが表示されずに終わる
2. 公開している画面をブラウザで開く。
   - 想定結果: 戻し先のバージョンの内容が表示される

## 旧バージョンの内容へ揃え直す

backend と frontend を、ともに旧タグの内容に戻してリリースする。CI がバージョンタグを打つアプリでは、旧タグを指定した再実行はできないため、旧タグより後の変更を打ち消してリリースする。打ち消す範囲にはワークフローの変更も含まれ、本番デプロイのワークフローが実行できなくなるため、ワークフローは main の現行のまま残す。

1. [変更の Pull Request とマージ](../github/pull-request.md)の「作業用のブランチの作成」を行う。
   - 想定結果: 作業用のブランチに切り替わる
2. タグを取得する。

   ```sh
   git fetch origin --tags
   ```

   - 想定結果: エラーが表示されずに終わる
3. 旧タグより後の変更を、コミットせずに打ち消す。

   ```sh
   git revert --no-commit {{戻すバージョンタグ}}..origin/main
   ```

   - 想定結果: エラーが表示されずに終わる
4. ワークフローを main の現行の内容に戻す。

   ```sh
   git checkout origin/main -- .github
   ```

   - 想定結果: エラーが表示されずに終わる
5. コミットする。

   ```sh
   git commit
   ```

   - 想定結果: コミットメッセージを編集する画面が開く
6. コミットメッセージを保存して閉じる。
   - 想定結果: 打ち消しのコミットができる
7. 「修正を新しいバージョンで出す」の手順 4 から 6 を行う。
   - 想定結果: 本番デプロイのすべてのジョブが成功する

## 切り戻し後の確認

1. backend の URL を表示する。

   ```sh
   gcloud run services describe {{サービス名}} \
     --region asia-northeast1 --project {{プロジェクト ID}} \
     --format 'value(status.url)'
   ```

   - 想定結果: `https://` で始まる URL が表示される
2. backend のヘルスチェックを呼ぶ。パスは、アプリのリポジトリの手順書で確認する。

   ```sh
   curl -s -o /dev/null -w "%{http_code}" {{backend の URL}}{{ヘルスチェックのパス}}
   ```

   - 想定結果: `200` と表示される
3. トラフィックの向き先を確かめる。

   ```sh
   gcloud run services describe {{サービス名}} \
     --region asia-northeast1 --project {{プロジェクト ID}} \
     --format yaml | grep -A5 traffic
   ```

   - 想定結果: `revisionName` と `percent` が、意図した向き先になっている
4. 公開している画面を開き、frontend のバージョンと主な操作を確かめる。
   - 想定結果: 意図したバージョンが表示され、主な操作が成功する

## 切り戻し状態の解消

恒久的な修正を「修正を新しいバージョンで出す」でリリースした後に行う。

1. トラフィックを最新のリビジョンに向ける。

   ```sh
   gcloud run services update-traffic {{サービス名}} \
     --region asia-northeast1 --project {{プロジェクト ID}} --to-latest
   ```

   - 想定結果: エラーが表示されずに終わる
2. 「切り戻し後の確認」を行う。
   - 想定結果: 最新のリビジョンが 100% のトラフィックを受けている

## 公開の緊急停止と解除

権利者からの申し立てを受けたときのように、サービス全体の公開をすぐに止めるときに行う。

### 停止する

1. frontend の配信を止める。プロジェクトに複数のサイトがあるときは、`--site {{サイト ID}}` を付ける。

   ```sh
   npx firebase-tools hosting:disable --project {{プロジェクト ID}}
   ```

   - 想定結果: 確認の入力欄が表示される
2. 確認に `y` を入力する。
   - 想定結果: エラーが表示されずに終わる
3. 公開している画面をブラウザで開く。
   - 想定結果: 「Site Not Found」が表示される
4. backend への公開アクセスを止める。反映には数分かかる。

   ```sh
   gcloud run services remove-iam-policy-binding {{サービス名}} \
     --region asia-northeast1 --project {{プロジェクト ID}} \
     --member=allUsers --role=roles/run.invoker
   ```

   - 想定結果: `Updated IAM policy for service [{{サービス名}}].` と表示される

### 解除する

frontend には、`hosting:disable` に対応する単体の再開コマンドがないため、停止前のバージョンを公開し直す。

1. backend に公開アクセスを付け直す。

   ```sh
   gcloud run services add-iam-policy-binding {{サービス名}} \
     --region asia-northeast1 --project {{プロジェクト ID}} \
     --member=allUsers --role=roles/run.invoker
   ```

   - 想定結果: `Updated IAM policy for service [{{サービス名}}].` と表示される
2. 「Firebase Hosting の切り戻し」で、停止前のバージョンを公開する。
   - 想定結果: 公開している画面に、停止前の内容が表示される
