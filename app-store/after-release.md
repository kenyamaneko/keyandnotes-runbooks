# App Store の公開後の運用

## 目的

App Store に公開したアプリの段階的公開を操作し、クラッシュ数とレビューを確認し、急ぎの修正の審査を依頼する。クラッシュが起きたときの対応は [Sentry](../sdk/sentry.md) の「クラッシュへの対応」に従う。

クラッシュ数とレビューは、公開の後 1 週間は毎日、その後は週に 1 回確認する。

## 始める前に必要なもの

- アプリを操作できる App Store Connect のアカウント。段階的公開の操作には Account Holder、Admin、App Manager のいずれかの役割が要る ([Apple の英語の説明](https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases))
- **入力する値**：アプリの名前 (アプリのリポジトリの手順書で確認する)

## 注意書き

- 画面の表示が想定結果と違う場合は、操作を中止し、表示を控えて原因を調べる
- App Store Connect の画面の言葉は、英語の表示のものである
- 段階的な公開を止めても、配信済みの端末は元に戻せない

## App Store Connect でアプリを開く

以降の手順で「App Store Connect でアプリを開く」と書いた操作は、[初回の設定](initial-setup.md)の「App Store Connect でアプリを開く」で行う。

## 段階的公開の一時停止

初回のリリースは全量で公開する。段階的な公開は既存のユーザーへの更新の配信にだけ働くため、初回は対象が無い。更新のリリースは、不具合の影響範囲を抑えるため段階的に公開する。段階的公開は、[TestFlight の配布と App Store の審査への提出](release.md) の「審査への提出」で有効にする。承認後は 7 日かけて順に配信される。操作の説明は [Apple の英語の説明](https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases) にある。

一時停止できる期間は、通算 30 日までである。

1. 「App Store Connect でアプリを開く」の手順を行う。
   - 想定結果: アプリの画面が表示される
2. 左のメニューの「iOS App」の下の、状態が「Ready for Distribution」のバージョンを押す。
   - 想定結果: バージョンの画面が表示される
3. 「Phased Release for Automatic Updates」の「Pause Phased Release」を選ぶ。
   - 想定結果: 一時停止が選ばれた状態になる
4. 「Save」を押す。
   - 想定結果: エラーが表示されずに保存が終わる

## クラッシュ数の確認

Sentry を使うアプリのクラッシュの確認は、[Sentry](../sdk/sentry.md) に従う。

1. 「App Store Connect でアプリを開く」の手順を行う。
   - 想定結果: アプリの画面が表示される
2. 「Analytics」のタブを押す。
   - 想定結果: 分析の画面が表示される。`This app is currently unavailable for Analytics.` が表示された場合は、ここで終える
3. 左のメニューの「Metrics」を押す。
   - 想定結果: 指標の画面が表示される
4. 指標で「Crashes」を選ぶ。
   - 想定結果: クラッシュ数が表示される。データの共有に同意したユーザーのデータが一定の数に満たない間は、表示されない

## レビューの確認

1. 「App Store Connect でアプリを開く」の手順を行う。
   - 想定結果: アプリの画面が表示される
2. 左のメニューの「Ratings and Reviews」を押す。
   - 想定結果: App Store のレビューの一覧が表示される

不具合の報告があれば、GitHub の Issue に起票する ([Sentry](../sdk/sentry.md)の「クラッシュへの対応」)。

## 優先審査の依頼

修正したバージョンを審査に提出した後に行う。提出するときは、[TestFlight の配布と App Store の審査への提出](release.md) の「審査への提出」で、「Save」を押す前に「Notes」に不具合の内容を書く。

1. ブラウザで [優先審査のリクエストのページ](https://developer.apple.com/contact/app-store/?topic=expedite) を開く。
   - 想定結果: Apple のサインインの画面か、「Contact the App Review Team」の画面が表示される
2. サインインの画面が表示された場合は、Apple のアカウントでサインインする。
   - 想定結果: 「Contact the App Review Team」の画面が表示される
3. 「App Name」の欄を押す。
   - 想定結果: アプリの一覧が表示される
4. 一覧の `{{アプリの名前}}` を押す。
   - 想定結果: 「App Name」にアプリの名前が表示される
5. 「Platform」で「iOS」を選ぶ。
   - 想定結果: 「iOS」が表示される
6. 「Send」を押す。
   - 想定結果: 優先審査のリクエストが Apple に送られている
