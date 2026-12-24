# RevenueCat の設定

## 目的

買い切り (非消耗型) の購入の状態を RevenueCat から取得するために、RevenueCat のプロジェクトとアプリ、鍵、商品、エンタイトルメント、オファリングを登録し、ストアのサーバー通知を RevenueCat に向ける。あわせて、ストアの申告に書く RevenueCat の回答を示す。

## 始める前に必要なもの

- RevenueCat のダッシュボードにサインインできるアカウント。Play ストアのアプリを編集できる権限が要る
- App Store Connect の Account Holder か Admin の役割 (In-App Purchase Key の発行)
- Google Play Console の「ユーザーと権限」でユーザーを招待できる権限
- サインイン済みの Google Cloud CLI (`gcloud`)。サインインは [Google Cloud のプロジェクトの準備](../google-cloud/project.md)の「gcloud のログインと ADC」で行う
- 共有の Google Cloud プロジェクト `keyandnotes-revenuecat` に、サービス アカウント `revenuecat-service@keyandnotes-revenuecat.iam.gserviceaccount.com` と、アプリの通知用の Pub/Sub のトピックがある。どちらも keyandnotes-revenuecat リポジトリの Terraform で作る。適用の操作は [Terraform の初回適用と反映](../google-cloud/terraform.md)に従う
- App Store の商品 ([App Store のアプリ内課金の設定](../app-store/in-app-purchase.md)の「アプリ内課金の商品の作成 (初回のみ)」) と、Google Play の 1 回限りのアイテム ([Google Play のアプリ内課金の設定](../google-play/in-app-purchase.md)の「1 回限りのアイテムの作成 (初回のみ)」) を作ってある

入力する値:

| 値 | 確認する場所 |
|---|---|
| `{{プロジェクト名}}` | RevenueCat の画面。新しく作る場合は自分で決める |
| `{{App Store のアプリの表示名}}`、`{{Play Store のアプリの表示名}}` | RevenueCat の画面に表示されるとおりのアプリの名前。新しく登録する場合は自分で決める |
| `{{アプリ名}}`、`{{バンドル ID}}`、`{{パッケージ名}}` | App Store Connect と Google Play Console のアプリの画面 |
| `{{商品 ID}}` | App Store Connect の「In-App Purchases」と、Google Play Console の「1 回限りのアイテム」 |
| `{{商品の表示名}}` | アプリのリポジトリの手順書 |
| `{{エンタイトルメントの識別子}}`、`{{エンタイトルメントの表示名}}` | アプリのリポジトリの手順書 |
| `{{オファリングの識別子}}`、`{{オファリングの表示名}}` | アプリのリポジトリの手順書 |
| `{{パッケージの識別子}}`、`{{パッケージの説明}}` | アプリのリポジトリの手順書 |
| `{{鍵の置き場所}}` | どのリポジトリにも含まれないフォルダを自分で決める |
| `{{鍵の名前}}` | 用途が分かる名前を自分で決める |

## 注意書き

- 画面の表示が想定結果と違う場合は、操作を中止し、表示を控えて原因を調べる
- コマンドがエラーを表示したら、エラーの内容に従って原因を直し、同じコマンドを実行し直す
- サービス アカウントの鍵の発行が、組織のポリシーで禁止されていて失敗する場合は、ポリシーを変えずに原因を確かめる
- サービス アカウントの鍵のファイルと p8 のファイルは、リポジトリに入れない
- In-App Purchase Key の p8 のファイルは、一度しかダウンロードできない
- 商品の ID は、App Store Connect、Google Play、RevenueCat で同じ値を使う
- Google Play の商品の種類は「Non-consumable」にする。ほかの種類にすると、購入が消費され、同じ商品を再び購入できてしまう ([RevenueCat の英語の説明](https://www.revenuecat.com/docs/getting-started/entitlements/android-products))
- オファリングの識別子は、作成した後に変えられない

## RevenueCat のプロジェクトを開く

以降の RevenueCat の操作は、この状態から始める。

1. ブラウザで [RevenueCat](https://app.revenuecat.com) にサインインする。
   - 想定結果: プロジェクトの画面が表示される
2. 画面の上部のプロジェクトのドロップダウンで、対象のプロジェクトを選ぶ。
   - 想定結果: 選んだプロジェクトの画面が表示される

## プロジェクトとアプリの登録

対象のプロジェクトとアプリがすでにある場合は行わない。先に [RevenueCat](https://app.revenuecat.com) にサインインする。

1. 画面の上部のプロジェクトのドロップダウンで、「+ Create new project」を押す ([RevenueCat の英語の説明](https://www.revenuecat.com/docs/projects/overview))。
   - 想定結果: プロジェクトを作る画面が表示される
2. プロジェクトの名前に `{{プロジェクト名}}` を入力して、プロジェクトを作る。
   - 想定結果: 作ったプロジェクトが開いている
3. プロジェクトの「Apps」で、App Store のアプリの追加を始める ([RevenueCat の英語の説明](https://www.revenuecat.com/docs/projects/connect-a-store))。
   - 想定結果: 「App name」と「Bundle ID」の入力欄が表示される
4. 「App name」に `{{App Store のアプリの表示名}}` を入力する。
   - 想定結果: 入力した値が表示される
5. 「Bundle ID」に `{{バンドル ID}}` を入力する。
   - 想定結果: 入力した値が表示される
6. アプリの設定を保存する。
   - 想定結果: 「Apps」の一覧に、App Store のアプリがある
7. 「Apps」で、Google Play のアプリの追加を始める。
   - 想定結果: 「App name」と「Package Name」の入力欄が表示される
8. 「App name」に `{{Play Store のアプリの表示名}}` を入力する。
   - 想定結果: 入力した値が表示される
9. 「Package Name」に `{{パッケージ名}}` を入力する。
   - 想定結果: 入力した値が表示される
10. アプリの設定を保存する。
    - 想定結果: 「Apps」の一覧に、Google Play のアプリがある

## サービス アカウントの鍵の発行

鍵は Terraform のステートに平文で残るため、Terraform では作らず、gcloud で発行する。gcloud の既定のプロジェクトは別のものになっていることがあるため、プロジェクトを必ず指定する。

1. ターミナルで、鍵の置き場を、どのリポジトリにも含まれない場所に作る。
   ```bash
   mkdir -p {{鍵の置き場所}} && chmod 700 {{鍵の置き場所}}
   ```
   - 想定結果: 何も表示されない
2. サービス アカウントの鍵を発行する。
   ```bash
   gcloud iam service-accounts keys create {{鍵の置き場所}}/keyandnotes-revenuecat-key.json \
     --iam-account=revenuecat-service@keyandnotes-revenuecat.iam.gserviceaccount.com \
     --project=keyandnotes-revenuecat
   ```
   - 想定結果: `created key` で始まり、鍵の種類 `json`、保存先、サービス アカウントを示す文が表示される ([Google Cloud の英語の説明](https://docs.cloud.google.com/iam/docs/keys-create-delete))

## Google Play Console への招待

サービス アカウントの招待は、アプリごとに行う。

1. ブラウザで [Google Play Console](https://play.google.com/console) にサインインする。
   - 想定結果: アプリの一覧が表示される
2. 左のメニューの「ユーザーと権限」を開く。
   - 想定結果: ユーザーの一覧が表示される。一覧に `revenuecat-service@keyandnotes-revenuecat.iam.gserviceaccount.com` がある場合は、手順 8 へ進む
3. 「新しいユーザーを招待」を押す ([Google の説明](https://support.google.com/googleplay/android-developer/answer/9844686?hl=ja))。
   - 想定結果: メールアドレスの入力欄と、権限を選ぶ欄が表示される
4. メールアドレスの欄に `revenuecat-service@keyandnotes-revenuecat.iam.gserviceaccount.com` を入力する。
   - 想定結果: 入力した値が表示される
5. 「アプリの権限」で、対象のアプリを追加する。
   - 想定結果: 対象のアプリが「アプリの権限」に表示される
6. 「アカウントの権限」で、次の 4 つにチェックを入れる。かっこの中は、英語の表示の名前である。
   - 「アプリ情報の閲覧、一括レポートのダウンロード（読み取り専用）」(View app information and download bulk reports (read-only))
   - 「売上データ、注文、解約アンケートの回答の閲覧」(View financial data, orders, and cancellation survey responses)
   - 「注文と定期購入の管理」(Manage orders and subscriptions)
   - 「ストアでの表示の管理」(Manage store presence)
   - 想定結果: 4 つにチェックが付く
7. 「ユーザーを招待」を押す。
   - 想定結果: ユーザーの一覧にサービス アカウントが表示される。ここで終える
8. 一覧に `revenuecat-service@keyandnotes-revenuecat.iam.gserviceaccount.com` があった場合は、そのユーザーを開き、「アプリの権限」に対象のアプリを追加して保存する。
   - 想定結果: そのユーザーの「アプリの権限」に、対象のアプリが表示される

## サービス アカウントの鍵の登録

アプリごとに行う。「RevenueCat のプロジェクトを開く」の後に行う。

1. RevenueCat の「Apps」を開き、対象の Play ストアのアプリを押す。
   - 想定結果: アプリの画面に「Service Account Credentials JSON」の欄が表示される
2. 「Service Account Credentials JSON」の欄に、発行した鍵のファイル `{{鍵の置き場所}}/keyandnotes-revenuecat-key.json` をアップロードする ([RevenueCat の英語の説明](https://www.revenuecat.com/docs/service-credentials/creating-play-service-credentials))。
   - 想定結果: アップロードしたファイルが欄に表示される
3. 変更を保存する。
   - 想定結果: エラーが表示されずに保存が終わる
4. 検証が通るまで待つ。最大 36 時間かかる。状態の表示を押して「Check credentials」を押すと、検証をやり直せる。
   - 想定結果: 鍵のファイルの状態が「Valid credentials」になる
5. ターミナルで、ローカルの鍵のファイルを削除する。Google Cloud 上の鍵は、RevenueCat が使い続けるため削除しない。再び要るときは、同じサービス アカウントで新しい鍵を発行する。
   ```bash
   rm {{鍵の置き場所}}/keyandnotes-revenuecat-key.json
   ```
   - 想定結果: 何も表示されない

## In-App Purchase Key の登録

この鍵がないと、購入が RevenueCat に記録されない。1 つの鍵は、同じ App Store Connect のアカウントのすべてのアプリに使える。手順 11 の前に、「RevenueCat のプロジェクトを開く」を行う。

1. ブラウザで [App Store Connect](https://appstoreconnect.apple.com) にサインインする。
   - 想定結果: ホームの画面が表示される
2. 画面の上部の「Users and Access」を押す。表示されていない場合は、上部の「…」を押してから押す。
   - 想定結果: ユーザーの画面が表示される
3. 「Integrations」のタブを押す。
   - 想定結果: 左に「Keys」が表示される
4. 左の「Keys」の下の「In-App Purchase」を押す ([Apple の説明](https://developer.apple.com/help/app-store-connect/configure-in-app-purchase-settings/generate-keys-for-in-app-purchases))。
   - 想定結果: In-App Purchase の鍵の画面が表示される。発行済みの鍵の p8 のファイルを保管してある場合は、手順 10 へ進む
5. 「Generate In-App Purchase Key」を押す。有効な鍵がすでにある場合は、追加のボタン (+) を押す。
   - 想定結果: 鍵の名前の入力欄が表示される
6. 鍵の名前に `{{鍵の名前}}` を入力する。
   - 想定結果: 入力した値が表示される
7. 「Generate」を押す。
   - 想定結果: 「Active」の下に、作った鍵が表示される
8. 作った鍵の「Download Key」を押す。
   - 想定結果: ダウンロードを確認する画面が表示される
9. 「Download」を押し、p8 のファイルを `{{鍵の置き場所}}` に保管する。
   - 想定結果: `{{鍵の置き場所}}` に p8 のファイルがある
10. In-App Purchase の鍵の画面で、Issuer ID と、使う鍵の Key ID を控える。
    - 想定結果: 2 つの値が控えてある
11. RevenueCat の「Apps」を開き、App Store のアプリを押す。
    - 想定結果: アプリの画面が表示される
12. 「In-app purchase key configuration」のタブを押す ([RevenueCat の英語の説明](https://www.revenuecat.com/docs/service-credentials/itunesconnect-app-specific-shared-secret/in-app-purchase-key-configuration))。
    - 想定結果: 鍵の入力欄が表示される
13. p8 のファイルをアップロードする。ファイル名は変えない。
    - 想定結果: アップロードしたファイル名が表示される
14. 「Issuer ID」に、控えた Issuer ID を入力する。「Key ID」の欄がある場合は、控えた Key ID を入力する。
    - 想定結果: 入力した値が表示される
15. 「Save changes」を押す。
    - 想定結果: 「Valid credentials」が表示される

## 商品の登録

「RevenueCat のプロジェクトを開く」の後に行う。商品が複数ある場合は、商品ごとに繰り返す。

### App Store の商品

1. 左のメニューの「Product catalog」の下の「Products」を押す。
   - 想定結果: 「Products」の画面が表示される
2. 「{{App Store のアプリの表示名}}」の欄の「New product」を押す。
   - 想定結果: 「New Product」の画面が表示される
3. 「Identifier」に `{{商品 ID}}` を入力する。
   - 想定結果: 入力した値が表示される
4. 「Display name」に `{{商品の表示名}}` を入力する。
   - 想定結果: 入力した値が表示される
5. 「Product type」で「Non-consumable」を選ぶ。
   - 想定結果: 「Non-consumable」が選ばれた状態になる
6. 「Create Product」を押す。
   - 想定結果: 作った商品が、「Products」の「{{App Store のアプリの表示名}}」の欄に表示される

### Google Play の商品

1. 「Products」の画面の「{{Play Store のアプリの表示名}}」の欄の「New product」を押す。
   - 想定結果: 「New Product」の画面が表示される
2. 「Display name」に `{{商品の表示名}}` を入力する。
   - 想定結果: 入力した値が表示される
3. 「Product type」で「Non-consumable」を選ぶ。
   - 想定結果: 「Google product identifier」と「RevenueCat product identifier」の入力欄が表示される
4. 「Google product identifier」に `{{商品 ID}}` を入力する。
   - 想定結果: 入力した値が表示される
5. 「RevenueCat product identifier」に `{{商品 ID}}` を入力する。
   - 想定結果: 入力した値が表示される
6. 「Create Product」を押す。
   - 想定結果: 作った商品が、「Products」の「{{Play Store のアプリの表示名}}」の欄に表示される

## エンタイトルメントの作成

商品ごとに別の機能を解放する場合は、エンタイトルメントごとに繰り返し、同じ機能を解放する App Store と Google Play の商品を結び付ける。

1. 左のメニューの「Product catalog」の下の「Entitlements」を押す。
   - 想定結果: エンタイトルメントの一覧が表示される
2. 「New entitlement」を押す。
   - 想定結果: 「Create from scratch」を含むメニューが表示される
3. 「Create from scratch」を押す。
   - 想定結果: 「Add entitlement」のダイアログが表示される
4. 「Identifier」に `{{エンタイトルメントの識別子}}` を入力する。
   - 想定結果: 入力した値が表示される
5. 「Display Name」に `{{エンタイトルメントの表示名}}` を入力する。
   - 想定結果: 入力した値が表示される
6. 「Add」を押す。
   - 想定結果: 一覧に作ったエンタイトルメントが表示される
7. 一覧の `{{エンタイトルメントの識別子}}` を押す。
   - 想定結果: そのエンタイトルメントの画面が表示される
8. 「Associated products」の欄の「Attach」を押す。
   - 想定結果: 「Attach products to "{{エンタイトルメントの表示名}}"」の画面が表示される
9. 一覧から、App Store の商品のチェックボックスを選ぶ。
   - 想定結果: 選んだ商品にチェックが付く
10. 一覧から、Google Play の商品のチェックボックスを選ぶ。
    - 想定結果: 選んだ商品にチェックが付く
11. 画面の下の「Attach」を押す。
    - 想定結果: 「Associated products」の欄に、2 つの商品が表示される

## オファリングの作成

パッケージが複数ある場合は、手順 6 から 11 をパッケージごとに繰り返してから、手順 12 に進む。

1. 左のメニューの「Product catalog」の下の「Offerings」を押す。
   - 想定結果: オファリングの一覧が表示される
2. 「New offering」を押す。
   - 想定結果: 「Create from scratch」を含むメニューが表示される
3. 「Create from scratch」を押す。
   - 想定結果: 「New Offering」の画面が表示される
4. 「Identifier」に `{{オファリングの識別子}}` を入力する。
   - 想定結果: 入力した値が表示される
5. 「Display Name」に `{{オファリングの表示名}}` を入力する。
   - 想定結果: 入力した値が表示される
6. 「Packages」のタブの「New Package」を押す。
   - 想定結果: パッケージの「Identifier」と「Description」の入力欄が表示される
7. 「Identifier」のドロップダウンで「Custom」を選ぶ。
   - 想定結果: 「Identifier」が入力欄になる
8. 「Identifier」に `{{パッケージの識別子}}` を入力する。
   - 想定結果: 入力した値が表示される
9. 「Description」に `{{パッケージの説明}}` を入力する。
   - 想定結果: 入力した値が表示される
10. 「Products」の「{{App Store のアプリの表示名}}」のドロップダウンで、`{{商品 ID}}` の商品を選ぶ。
    - 想定結果: 選んだ商品が表示される
11. 「Products」の「{{Play Store のアプリの表示名}}」のドロップダウンで、`{{商品 ID}}` の商品を選ぶ。
    - 想定結果: 選んだ商品が表示される
12. 画面の下の「Save」を押す。
    - 想定結果: 「Offerings」の一覧に作ったオファリングが表示され、「Packages」の欄が追加したパッケージの数になる
13. 一覧の `{{オファリングの識別子}}` の右の「Actions」の「...」を押す。
    - 想定結果: 「Make Default」を含むメニューが表示される
14. 「Make Default」を押す。
    - 想定結果: 一覧の `{{オファリングの識別子}}` の左に、既定のオファリングを示すマークが付く

## ストアのサーバー通知の接続

アプリごとに行う。「RevenueCat のプロジェクトを開く」の後に行う。

### App Store の通知

1. 左のメニューの「Apps」を押す。
   - 想定結果: アプリの一覧が表示される
2. 「{{App Store のアプリの表示名}}」を押す。
   - 想定結果: 「{{App Store のアプリの表示名}}」の画面が表示される
3. 「Apple Server to Server notification settings」の「Apply in App Store Connect」を押す。
   - 想定結果: 本番とサンドボックスの両方の URL が、App Store Connect に設定される ([RevenueCat の英語の説明](https://www.revenuecat.com/docs/platform-resources/server-notifications/apple-server-notifications))
4. [App Store Connect](https://appstoreconnect.apple.com) の「Apps」の `{{アプリ名}}`を押す。
   - 想定結果: アプリの画面が表示される
5. 左のメニューの「General」の下の「App Information」を押す。
   - 想定結果: 「App Information」の画面が表示される
6. 「App Store Server Notifications」の「Production Server URL」と「Sandbox Server URL」を見る。
   - 想定結果: 両方に、`https://api.revenuecat.com/v1/incoming-webhooks/apple-server-to-server-notification/` で始まる URL が表示される

### Google Play の通知

通知用の Pub/Sub のトピックは、アプリごとに Terraform が `keyandnotes-revenuecat` に作る。Google Play Console の「トピック名」の欄は Google Play のアプリごとに一つのため、同じ Google Play のアプリに複数の RevenueCat のアプリを紐付けている場合は、通知を受ける RevenueCat のアプリを一つに決めて行う。

1. [RevenueCat](https://app.revenuecat.com) の左のメニューの「Apps」を押す。
   - 想定結果: アプリの一覧が表示される
2. 「{{Play Store のアプリの表示名}}」を押す。
   - 想定結果: 「{{Play Store のアプリの表示名}}」の画面が表示される
3. 「Google developer notifications」の「Connect to Google」を押す ([RevenueCat の英語の説明](https://www.revenuecat.com/docs/platform-resources/server-notifications/google-server-notifications))。
   - 想定結果: トピックを選ぶ一覧か、トピック ID が表示される
4. 一覧が表示された場合は、このアプリ用にすでにあるトピックを選ぶ。
   - 想定結果: トピック ID が表示される
5. トピック ID をコピーする。
   - 想定結果: トピック ID がクリップボードに入る
6. [Google Play Console](https://play.google.com/console) で `{{アプリ名}}` を開く。
   - 想定結果: アプリのダッシュボードが表示される
7. 左のメニューの「Google Play で収益化する」の下の「収益化のセットアップ」を押す。
   - 想定結果: 「リアルタイム デベロッパー通知」の欄が表示される
8. 「リアルタイム デベロッパー通知」の「リアルタイムの通知を有効にする」にチェックを付ける。
   - 想定結果: チェックが付く
9. 「トピック名」に、コピーしたトピック ID を貼り付ける。
   - 想定結果: 貼り付けた値が表示される
10. 「通知の内容」で「定期購入、取り消し済みの購入、すべての 1 回限りのアイテム」を選ぶ。
    - 想定結果: 選んだ項目が選ばれた状態になる
11. 画面の右下の「変更を保存」を押す。
    - 想定結果: エラーが表示されずに保存が終わる
12. 「テスト通知を送信」を押す。
    - 想定結果: RevenueCat の「Google developer notifications」の「Last received」に、最近の時刻が表示される

## サンドボックスの購入の記録の確認

購入の確認で行った購入が、RevenueCat に記録されたことを確かめる。「RevenueCat のプロジェクトを開く」の後に行う。

1. 「Overview」の指標の上の「Sandbox data」をオンにする ([RevenueCat の英語の説明](https://www.revenuecat.com/docs/test-and-launch/sandbox))。
   - 想定結果: サンドボックスの購入が指標に含まれる
2. 確認した端末の顧客の画面を開き、「Customer History」を確かめる。
   - 想定結果: 確認で行った購入が記録されている

## ストアの申告の回答

申告の画面の操作と、複数の SDK の回答の合わせ方は、[App Store の初回の設定](../app-store/initial-setup.md)の「プライバシーの回答 (初回のみ)」と、[Google Play の初回の設定](../google-play/initial-setup.md)の「データ セーフティ」に従う。

### App Store のプライバシー

| データの種類 | 利用目的 | ユーザーに紐付け | トラッキング |
|---|---|---|---|
| Purchases | Analytics、App Functionality | 下の条件で決める | アプリがトラッキングの許可を求めない場合は No |

- RevenueCat の匿名のユーザー ID を使い、個人を識別する手段が無い場合は、紐付けは「No」
- メールアドレスなどの連絡先に結び付くユーザー ID を指定している場合は、紐付けは「Yes」にし、データの種類の「User ID」も申告する
- 顧客の属性で名前・メールアドレス・電話番号を集めている場合は、「Contact Info」の申告も要ることがある

出典は [RevenueCat の英語の説明](https://www.revenuecat.com/docs/platform-resources/apple-platform-resources/apple-app-privacy)である。

### Google Play のデータ セーフティ

| データの種類 | 収集 | 共有 | 一時的な処理 | 必須か任意か | 収集の目的 |
|---|---|---|---|---|---|
| 「財務情報」の「購入履歴」 | する | しない | しない | 必須 | アプリの機能、分析 |

- 転送時の暗号化は「はい」
- サービス プロバイダに当たらない外部サービスに購入の情報を連携している場合は、「共有」の申告も要ることがある

出典は [RevenueCat の英語の説明](https://www.revenuecat.com/docs/platform-resources/google-platform-resources/google-plays-data-safety)である。
