# AdMob の設定と本番確認

## 目的

AdMob で広告を配信するアプリについて、本番で広告を出せる状態かを確かめ、ストアの申告に書く AdMob の回答を示す。

## 始める前に必要なもの

- AdMob のアカウントと、AdMob に登録したアプリ
- AdMob の「プライバシーとメッセージ」に作った、欧州の規制に関するメッセージ
- ストアの開発者のウェブサイトに、app-ads.txt を置いたドメインの URL を登録してある。登録の操作は [App Store の初回の設定](../app-store/initial-setup.md)の「掲載情報の登録 (初回のみ)」と、[Google Play の初回の設定](../google-play/initial-setup.md)の「連絡先とウェブサイトの登録 (初回のみ)」に従う
- app-ads.txt は、`https://keyandnotes.com/app-ads.txt` で配信する。ファイルは keyandnotes-web リポジトリの `public/app-ads.txt` である。仕様上、ドメインのルートに置く
- **入力する値**：`{{アプリ名}}` は AdMob のアプリの一覧で確認する。`{{パッケージ名}}` は Google Play Console のアプリの画面で確認する

## 注意書き

- 画面の表示が想定結果と違う場合は、操作を中止し、表示を控えて原因を調べる
- 欧州の規制に関するメッセージが未公開だと、EEA で同意の画面を出せず、広告の初期化が失敗する
- AdMob の publisher ID を変えた場合は、keyandnotes-web の `public/app-ads.txt` を書き換え、[プライバシーポリシーの更新と公開](../web/privacy-policy.md)の「作業用のブランチの作成」と「公開」の手順で公開する

## AdMob にサインインする

以降の AdMob の操作は、この状態から始める。

1. ブラウザで [AdMob](https://apps.admob.com) にサインインする。
   - 想定結果: ホームの画面が表示される

## 欧州の規制に関するメッセージの公開

1. 「プライバシーとメッセージ」を開く。
   - 想定結果: メッセージの種類の一覧が表示される
2. 欧州の規制に関するメッセージの「管理」を押す。
   - 想定結果: メッセージの一覧が表示される
3. このアプリのメッセージの「ステータス」を確かめる。
   - 想定結果: 「公開」になっている。なっていない場合は、手順 4 と 5 を行う
4. 「公開」になっていない場合は、メッセージの「非公開」の切り替えを押す。
   - 想定結果: 確認の画面が表示される
5. 手順 4 を行った場合は、「はい」を押す。
   - 想定結果: 切り替えが「公開」になる

## アプリストアの詳細の登録

ストアに公開されていないアプリは、AdMob の検索結果に出ない。このため、アプリがストアで公開された後に行う。公開の直後は、検索結果に出るまで 24 から 48 時間、長いと 1 週間ほどかかる。Android と iOS のアプリで、それぞれの手順を行う。

### Android のアプリ

1. 左のメニューの「アプリ」の「すべてのアプリを表示」を開く。
   - 想定結果: アプリの一覧が表示される
2. 一覧の `{{アプリ名}}` (Android) を開く。
   - 想定結果: アプリの画面が表示される
3. 左のメニューの「アプリの設定」を開く。
   - 想定結果: 「アプリ情報」に「アプリストアの詳細」が表示される
4. 「アプリストアの詳細」の右の「追加」を押す。
   - 想定結果: 「アプリにストア情報を追加する」の画面が表示される
5. 「Google Play」の検索欄に `{{パッケージ名}}` を入力する。
   - 想定結果: 検索欄に入力した文字が表示される
6. 「検索」を押す。
   - 想定結果: 検索結果にアプリが表示される。表示されない場合は、Google Play でアプリが公開されているかを確かめ、公開されていれば 24 時間以上たってから手順 4 からやり直す
7. 検索結果のアプリを選び、「次へ」を押す。
   - 想定結果: 「パッケージ名を確認」の画面が表示される
8. 「パッケージ名を確認」の画面で、Android パッケージ名が `{{パッケージ名}}` になっていることを確かめる。
   - 想定結果: Android パッケージ名に `{{パッケージ名}}` が自動的に入力されている。違う場合は、手順 7 で選んだアプリが違うので、手順 4 からやり直す
9. 「アプリを追加」を押す。
   - 想定結果: 「アプリの設定」の「アプリストアの詳細」に、アプリの登録が表示される

### iOS のアプリ

画面の言葉は [Google の説明](https://support.google.com/admob/answer/10037806?hl=ja)による。

1. 左のメニューの「アプリ」の「すべてのアプリを表示」を開く。
   - 想定結果: アプリの一覧が表示される
2. 一覧の `{{アプリ名}}` (iOS) を開く。
   - 想定結果: アプリの画面が表示される
3. 左のメニューの「アプリの設定」を開く。
   - 想定結果: 「アプリストア」の欄が表示される
4. 「アプリストア」の「ストアを追加」を押す。
   - 想定結果: アプリの検索欄が表示される
5. 検索欄に `{{アプリ名}}` を入力して、検索する。
   - 想定結果: 検索結果にアプリが表示される
6. 対象のアプリの「追加」を押す。
   - 想定結果: アプリが選ばれた状態になる
7. 「続行」を押す。
   - 想定結果: アプリ名と Apple Store ID が自動的に入力されている
8. 「アプリを追加」を押す。
   - 想定結果: 「アプリストア」の欄に、追加した登録が表示される

## app-ads.txt の確認

確認の結果は、アプリがストアに公開された後に表示される。

1. 左のメニューの「アプリ」の「すべてのアプリを表示」を開く。
   - 想定結果: アプリの一覧が表示される
2. 「app-ads.txt」タブを開く。
   - 想定結果: アプリの行に「app-ads.txt ファイルが見つかり、確認されました。」と表示される。表示される場合は、ここで終える
3. ブラウザで `https://keyandnotes.com/app-ads.txt` を開く。
   - 想定結果: ブラウザに app-ads.txt の内容が表示される
4. 「app-ads.txt」タブで、アプリの行を開く。
   - 想定結果: 確認の詳細が表示される
5. 「アップデートを確認」を押す。確認には最大 24 時間かかる。
   - 想定結果: 確認の結果が更新される

## ストアの申告の回答

申告の画面の操作と、複数の SDK の回答の合わせ方は、[App Store の初回の設定](../app-store/initial-setup.md)の「プライバシーの回答 (初回のみ)」と、[Google Play の初回の設定](../google-play/initial-setup.md)の「データ セーフティ」に従う。

### App Store のプライバシー

次の表は、Google Mobile Ads SDK と User Messaging Platform の宣言を合わせたものである。宣言は、`ios/Pods` の中の `PrivacyInfo.xcprivacy` で確認する。

| データの種類 | 利用目的 | ユーザーに紐付け |
|---|---|---|
| Coarse Location | Third-Party Advertising、Developer’s Advertising or Marketing、Analytics、App Functionality | Yes |
| Device ID | Third-Party Advertising、Developer’s Advertising or Marketing、Analytics | Yes |
| Product Interaction | Third-Party Advertising、Developer’s Advertising or Marketing、Analytics、App Functionality | Yes |
| Advertising Data | Third-Party Advertising、Developer’s Advertising or Marketing、Analytics | Yes |
| Crash Data | Analytics | No |
| Performance Data | Third-Party Advertising、Developer’s Advertising or Marketing、Analytics、App Functionality | SDK の宣言に合わせるなら No、Google の説明に合わせるなら Yes |
| Other Diagnostic Data | Third-Party Advertising、Developer’s Advertising or Marketing、Analytics | No |

Performance Data の紐付けは、SDK の宣言では「No」だが、[Google の英語の説明](https://developers.google.com/admob/ios/privacy/data-disclosure)ではユーザーに紐付くデータである。どちらに合わせるかは、アプリのリポジトリの手順書で確認する。

アプリがトラッキングの許可を求めない場合は、どの種類もトラッキングに使わないと回答する。Google Mobile Ads SDK の宣言では、Device ID がトラッキングに使う種類になっている。

### App Store の年齢制限指定

「Advertising」は「YES」を選ぶ。

### Google Play のデータ セーフティ

| データの種類 | 収集 | 共有 | 一時的な処理 | 必須か任意か | 収集の目的 | 共有の目的 |
|---|---|---|---|---|---|---|
| 「位置情報」の「おおよその現在地」 | する | する | しない | 必須 | 分析、広告、不正行為防止 | 分析、広告、不正行為防止 |
| 「アプリのアクティビティ」の「アプリのインタラクション数」 | する | する | しない | 必須 | 分析、広告、不正行為防止 | 分析、広告、不正行為防止 |
| 「アプリの情報、パフォーマンス」の「クラッシュログ」 | する | する | しない | 必須 | 分析、広告、不正行為防止 | 分析、広告、不正行為防止 |
| 「アプリの情報、パフォーマンス」の「診断情報」 | する | する | しない | 必須 | 分析、広告、不正行為防止 | 分析、広告、不正行為防止 |
| 「デバイスまたはその他の ID」 | する | する | しない | ユーザーが収集をオフにできないアプリは必須、できるアプリは任意 | 分析、広告、不正行為防止 | 分析、広告、不正行為防止 |

- 表の「広告」は「広告、マーケティング」、「不正行為防止」は「不正行為防止、セキュリティ、コンプライアンス」を指す
- 「クラッシュログ」は、Google の説明で、SDK が自動で収集・共有する診断情報に含まれている
- 転送時の暗号化は「はい」

出典は [Google の説明](https://developers.google.com/admob/android/privacy/play-data-disclosure?hl=ja)である。

### Google Play のその他の申告

- **広告**：「はい、このアプリには広告が含まれています」を選ぶ
- **広告 ID**：「はい」を選ぶ。広告の SDK が、広告 ID の権限をアプリに追加するためである
- **広告 ID の用途**：「分析」「広告、マーケティング」「不正行為防止、セキュリティ、コンプライアンス」にチェックを入れる ([Google の説明](https://developers.google.com/admob/android/privacy/play-data-disclosure?hl=ja))
