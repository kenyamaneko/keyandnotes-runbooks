# Terraform の初回適用と反映

## 目的

環境ごとに状態ファイル用のバケットを作り、Terraform で Google Cloud のインフラを作り、以後の変更を反映する。

## 始める前に必要なもの

- [Google Cloud のプロジェクトの準備](project.md) を終えていて、対象のプロジェクトのオーナーである
- Terraform (バージョンはアプリのリポジトリの手順書で確認する)
- イメージを手でプッシュするアプリでは、`docker`
- アプリのリポジトリをクローンしてあり、依存パッケージを入れてある
- Terraform が請求先アカウントの権限を付与するアプリでは、請求先アカウントの管理者の権限
- 適用の前に `terraform.tfvars` の値を書き換えるアプリでは、アプリのリポジトリの手順書に従って書き換えてある。`terraform.tfvars.example` から作るアプリでは、「terraform.tfvars の作成」で作る
- 入力する値。次の値は、アプリのリポジトリの手順書と Terraform のファイルで確認する
  - `{{プロジェクト ID}}`、`{{環境}}`
  - `{{バケット名}}`: 状態ファイル用のバケットの名前。backend の設定ファイルの `bucket` と同じ値にする
  - `{{Terraform のフォルダ}}`、`{{ビルドの起点のフォルダ}}`: クローンしたリポジトリの中のフォルダの、手元のマシンでの場所
  - `{{Dockerfile}}`: ビルドの起点のフォルダから見た Dockerfile の場所
  - `{{リポジトリ名}}` (Artifact Registry)、`{{イメージ名}}`、`{{タグ}}`

## 注意書き

- `terraform apply` は実物のリソースを作り、変える。表示された計画に意図しない削除があるときは、`yes` を入力せず中止する
- 削除保護をかけたリソースは、そのままでは削除できない
- Firestore のデータベースの種類と場所は、作った後に変えられない
- 想定結果にならないときは、表示されたエラーの原因を直して、同じ手順を実行し直す
- API を有効にした直後は、リソースの作成が失敗することがある。`API has not been used in project` のエラーになったときは、数分待ってから適用し直す

## 状態ファイル用バケットの作成

状態ファイルは、環境ごとに、そのプロジェクトのバケットに置く。環境ごとに、初回だけ行う。

### リポジトリに `bootstrap` のフォルダがないとき

1. バケットを作る。

   ```sh
   gcloud storage buckets create gs://{{バケット名}} --project={{プロジェクト ID}} --location=asia-northeast1 --uniform-bucket-level-access --public-access-prevention
   ```

   - 想定結果: `Creating gs://{{バケット名}}/...` と表示される
2. バケットのバージョニングを有効にする。

   ```sh
   gcloud storage buckets update gs://{{バケット名}} --versioning
   ```

   - 想定結果: `Updating gs://{{バケット名}}/...` と表示される

### リポジトリに `bootstrap` のフォルダがあるとき

ローカルの状態ファイルを使う `bootstrap` の Terraform が、状態ファイル用のバケットを作り、Terraform が API を有効にするために使う API を有効にする。

1. リポジトリのルートで、`bootstrap` を初期化する。

   ```sh
   terraform -chdir=bootstrap init
   ```

   - 想定結果: `Terraform has been successfully initialized!` と表示される
2. 適用する。

   ```sh
   terraform -chdir=bootstrap apply
   ```

   - 想定結果: 作成するリソースの一覧と `Enter a value:` が表示される
3. 一覧を確かめて、`yes` を入力する。
   - 想定結果: `Apply complete!` と表示される

`bootstrap` の状態ファイルはリポジトリに含めず、バケットを作り直すときまで保管する。

## init と apply

全体を適用する手順である。初回の適用では、先に「Terraform の適用の順番」を読む。

1. Terraform のフォルダに移動する。

   ```sh
   cd {{Terraform のフォルダ}}
   ```

   - 想定結果: 何も表示されない
2. アプリのリポジトリの手順書が環境変数で渡すと定めている値があるときは、設定する。値を確認する場所も、アプリのリポジトリの手順書で確認する。

   ```sh
   export TF_VAR_{{変数名}}='{{値}}'
   ```

   - 想定結果: 何も表示されない
3. 初期化する。環境ごとの backend の設定ファイル (`environments/{{環境}}/backend.gcs.tfbackend`) があるアプリは、次のコマンドを実行する。ないアプリは `terraform init` を実行する。

   ```sh
   terraform init -reconfigure -backend-config=environments/{{環境}}/backend.gcs.tfbackend
   ```

   - 想定結果: `Terraform has been successfully initialized!` と表示される
4. 適用する。環境ごとの変数のファイル (`environments/{{環境}}/terraform.tfvars`) があるアプリは、次のコマンドを実行する。ないアプリは `terraform apply` を実行する。

   ```sh
   terraform apply -var-file=environments/{{環境}}/terraform.tfvars
   ```

   - 想定結果: 作成または変更するリソースの一覧と `Enter a value:` が表示される
5. 一覧を確かめて、`yes` を入力する。
   - 想定結果: `Apply complete!` と、出力の値が表示される

環境が複数あるアプリは、環境ごとに手順 2 から 5 を行う。

## Terraform の適用の順番

初回の適用の順番は、Terraform の Cloud Run のサービスやジョブの定義にある `image` の値で分かれる。Cloud Run は作成時にコンテナを起動するため、指定したイメージとシークレットが揃う前に全体を適用すると失敗する。

| `image` の値 | 順番 |
|---|---|
| アプリの Artifact Registry のイメージ | 「適用を 2 回に分ける」 |
| 公開されているサンプルのイメージ | 「init と apply」で 1 回で適用する。本来のイメージには、デプロイで差し替わる |

Terraform が Cloud Run を作らないアプリは、「init と apply」で 1 回で適用する。アプリのリポジトリの手順書が最初のデプロイのコマンドを定めているときは、適用の後に次の順で行う。

- [Secret Manager への値の登録](secrets.md) で、アプリが読むシークレットの値をすべて登録する
- 「最初のイメージのプッシュ」を行う
- 手順書の最初のデプロイのコマンドを実行する。シークレットの値が未登録だと、起動に失敗する

サンプルのイメージを使うアプリで、定期実行がサンプルのイメージを起動すると失敗するものは、定期実行の時刻を避けて適用し、続けてデプロイする。

### Firestore を作るアプリの、初回の適用の前の確認

1. プロジェクトに Firestore のデータベースがまだ無いことを確かめる。

   ```sh
   gcloud firestore databases list --project {{プロジェクト ID}}
   ```

   - 想定結果: `(default)` のデータベースが表示されない。別の種類や場所のデータベースがあるときは、適用せずに対応を相談する

### 適用を 2 回に分ける

1 回目の適用の前に、「init と apply」の手順 1 から 3 を行う。`-target` に指定するリソース名は、アプリのリポジトリの手順書で確認する。環境ごとの変数のファイルがないアプリは、`-var-file` を付けずに適用する。

1. Artifact Registry と、シークレットを読む権限を指定して適用する。依存する API・サービス アカウント・シークレットも作られる。

   ```sh
   terraform apply -var-file=environments/{{環境}}/terraform.tfvars \
     -target={{Artifact Registry のリソース}} \
     -target={{シークレットを読む権限のリソース}}
   ```

   - 想定結果: 作成するリソースの一覧と `Enter a value:` が表示される
2. 一覧を確かめて、`yes` を入力する。
   - 想定結果: `Apply complete!` と表示される
3. [Secret Manager への値の登録](secrets.md) の手順で、アプリが読むシークレットの値をすべて登録する。
   - 想定結果: すべてのシークレットに、`enabled` のバージョンがある
4. 「最初のイメージのプッシュ」の手順をすべて行う。Terraform が Cloud Run の起動に必要な環境変数を設定しないアプリは、代わりに「サンプルのイメージの登録」の手順をすべて行う。
   - 想定結果: プッシュしたイメージが一覧に表示される
5. 「init と apply」の手順 1、4、5 を行い、全体を適用する。
   - 想定結果: `Apply complete!` と、出力の値が表示される

## 最初のイメージのプッシュ

初回のイメージだけを手で作る。以後は CI がプッシュする。イメージが複数あるアプリは、手順 4 と 5 をイメージごとに行う。`--platform linux/amd64` を付けずに Apple Silicon の Mac で作ったイメージは、Cloud Run で `exec format error` になる。

1. ビルドの起点のフォルダに移動する。

   ```sh
   cd {{ビルドの起点のフォルダ}}
   ```

   - 想定結果: 何も表示されない
2. Docker の認証を設定する。

   ```sh
   gcloud auth configure-docker asia-northeast1-docker.pkg.dev
   ```

   - 想定結果: 設定の内容と、続けるかの確認が表示される。設定済みのときは確認されない
3. 確認が表示されたときは、`y` を入力する。
   - 想定結果: エラーが表示されずに終わる
4. イメージをビルドしてプッシュする。

   ```sh
   docker buildx build --platform linux/amd64 -f {{Dockerfile}} \
     -t asia-northeast1-docker.pkg.dev/{{プロジェクト ID}}/{{リポジトリ名}}/{{イメージ名}}:{{タグ}} --push .
   ```

   - 想定結果: エラーが表示されずに終わる
5. イメージが登録されたことを確かめる。

   ```sh
   gcloud artifacts docker images list asia-northeast1-docker.pkg.dev/{{プロジェクト ID}}/{{リポジトリ名}}/{{イメージ名}} --include-tags
   ```

   - 想定結果: `TAGS` が `{{タグ}}` の行が表示される

## サンプルのイメージの登録

Terraform が Cloud Run の起動に必要な環境変数を設定しないアプリでは、アプリのイメージは適用の時点で起動に失敗する。公開されているサンプルのイメージを、Terraform の定義の `image` と同じ名前とタグで登録する。本来のイメージには、デプロイで差し替わる。

1. Docker の認証を設定する。

   ```sh
   gcloud auth configure-docker asia-northeast1-docker.pkg.dev
   ```

   - 想定結果: 設定の内容と、続けるかの確認が表示される。設定済みのときは確認されない
2. 確認が表示されたときは、`y` を入力する。
   - 想定結果: エラーが表示されずに終わる
3. サンプルのイメージを取得する。

   ```sh
   docker pull --platform linux/amd64 us-docker.pkg.dev/cloudrun/container/hello:latest
   ```

   - 想定結果: `Status:` で始まる行が表示される
4. サンプルのイメージに、登録先の名前とタグを付ける。

   ```sh
   docker tag us-docker.pkg.dev/cloudrun/container/hello:latest asia-northeast1-docker.pkg.dev/{{プロジェクト ID}}/{{リポジトリ名}}/{{イメージ名}}:{{タグ}}
   ```

   - 想定結果: 何も表示されない
5. イメージをプッシュする。

   ```sh
   docker push asia-northeast1-docker.pkg.dev/{{プロジェクト ID}}/{{リポジトリ名}}/{{イメージ名}}:{{タグ}}
   ```

   - 想定結果: `digest:` を含む行が表示される
6. イメージが登録されたことを確かめる。

   ```sh
   gcloud artifacts docker images list asia-northeast1-docker.pkg.dev/{{プロジェクト ID}}/{{リポジトリ名}}/{{イメージ名}} --include-tags
   ```

   - 想定結果: `TAGS` が `{{タグ}}` の行が表示される

## 適用の後の作業

アプリが使うものだけを行う。

- [Secret Manager への値の登録](secrets.md)
- [GitHub の変数とシークレットの登録](../github/actions-settings.md)
- [Google でのログインの有効化とテストユーザーの作成](firebase-auth.md)
- [Cloud Monitoring の Slack の通知チャネル](slack-alert.md)

## 2 回目以降の反映

アプリのリポジトリの手順書が main からの反映を定めているときは、反映する変更を main にマージしてから行う。

1. 反映する変更を含むコミットをチェックアウトする。main からの反映では、次のコマンドを実行する。

   ```sh
   git switch main && git pull
   ```

   - 想定結果: マージした変更が取り込まれる
2. [Google Cloud のプロジェクトの準備](project.md) の「gcloud のログインと ADC」の手順 2 を行う。
   - 想定結果: `Credentials saved to file:` で始まる行が表示される
3. 「init と apply」の手順 1 から 3 を行う。
   - 想定結果: `Terraform has been successfully initialized!` と表示される
4. 差分を表示し、変更の意図どおりであることを確かめる。環境ごとの変数のファイルがないアプリは、`terraform plan` を実行する。

   ```sh
   terraform plan -var-file=environments/{{環境}}/terraform.tfvars
   ```

   - 想定結果: 意図した変更だけが表示される
5. 「init と apply」の手順 4 と 5 を行う。
   - 想定結果: `Apply complete!` と表示される

## terraform.tfvars の作成

`terraform.tfvars.example` から変数のファイルを作るアプリで行う。メールアドレスなどの値を含むため、作ったファイルはコミットしない。

1. Terraform のフォルダに移動する。

   ```sh
   cd {{Terraform のフォルダ}}
   ```

   - 想定結果: 何も表示されない
2. 例のファイルを写す。

   ```sh
   cp terraform.tfvars.example terraform.tfvars
   ```

   - 想定結果: 何も表示されない
3. ファイルを開く。

   ```sh
   open -e terraform.tfvars
   ```

   - 想定結果: テキストエディットにファイルが開く
4. アプリのリポジトリの手順書に従って、値を書き換える。
   - 想定結果: すべての値が、自分の環境の値になっている
5. command キーと S キーを押して保存する。
   - 想定結果: エラーが表示されずに保存が終わる

## 差分が無いことの確認

Terraform の外の操作 (例: ワークフローでのデプロイ) の後に、Terraform の定義と実物に差分が無いことを確かめる。「init と apply」の手順 1 と 3 を終えた状態で行う。`{{リソースのアドレス}}` と `{{変数名}}` は、アプリのリポジトリの手順書で確認する。環境変数で渡す値が無いアプリは、手順 1 と 2 を行わない。

1. 環境変数で渡す値を、状態ファイルから確認する。

   ```sh
   terraform state show {{リソースのアドレス}}
   ```

   - 想定結果: リソースの値が表示される
2. 手順 1 で確認した値を、環境変数に設定する。

   ```sh
   export TF_VAR_{{変数名}}='{{値}}'
   ```

   - 想定結果: 何も表示されない
3. 差分を表示する。環境ごとの変数のファイルがないアプリは、`terraform plan` を実行する。

   ```sh
   terraform plan -var-file=environments/{{環境}}/terraform.tfvars
   ```

   - 想定結果: `No changes.` と表示される
