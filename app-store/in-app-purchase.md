# App Store のアプリ内課金の設定

## 目的

有料アプリ契約、税と口座の情報、非消耗型のアプリ内課金の商品を登録し、商品をアプリの審査に含める。

## 始める前に必要なもの

- 有料アプリ契約への同意には、Account Holder の役割 ([Apple の英語の説明](https://developer.apple.com/help/app-store-connect/manage-agreements/sign-and-update-agreements))
- 税と口座の情報の登録には、Account Holder、Admin、Finance のいずれかの役割。Admin か Finance が入力した口座の情報は、Account Holder の承認の後に処理される ([Apple の英語の説明](https://developer.apple.com/help/app-store-connect/manage-banking-information/enter-banking-information))
- 商品の作成には、Account Holder、Admin、App Manager、Developer、Marketing のいずれかの役割
- 商品の作成の前に、[App Store の初回の設定](initial-setup.md) の「App Store Connect のアプリの作成 (初回のみ)」を終えてある
- **入力する値**：税の情報、口座の情報、商品の ID、管理用の名前、価格、提供する国と地域、表示名、説明、審査用のスクリーンショット

手順の `{{...}}` の値は、特に書かない限り、アプリのリポジトリの手順書で確認する。税と口座の情報は、契約者本人の書類と銀行の情報で確認する。管理用の名前は、自分で決める。

## 注意書き

- 画面の表示が想定結果と違う場合は、操作を中止し、表示を控える
- App Store Connect の画面の言葉は、英語の表示のものである
- 有料アプリ契約への同意は、取り消せない ([Apple の英語の説明](https://developer.apple.com/help/app-store-connect/manage-agreements/sign-and-update-agreements))
- 有料アプリ契約の更新版が出ている場合は、同意するまで、新しいアプリもアプリ内課金の商品も作れない ([Apple の英語の説明](https://developer.apple.com/help/app-store-connect/manage-agreements/sign-and-update-agreements))
- 有料アプリ契約が有効でないと、サンドボックスでアプリ内課金を試せない
- 商品の ID と商品の種類は、保存した後に変更できない。商品を削除しても、同じアプリで同じ ID を再利用できない ([Apple の英語の説明](https://developer.apple.com/help/app-store-connect/reference/in-app-purchases-and-subscriptions/in-app-purchase-information))
- Google Play や RevenueCat も使うアプリでは、商品の ID を App Store と同じ値にする
- 商品の情報の変更は、サンドボックスに反映されるまで最大 1 時間かかる

## App Store Connect でアプリを開く

以降の手順で「App Store Connect でアプリを開く」と書いた操作は、[初回の設定](initial-setup.md)の「App Store Connect でアプリを開く」で行う。

## 有料アプリ契約への同意 (アカウントで初回のみ)

1. 「App Store Connect でアプリを開く」の手順 1 を行う。
   - 想定結果: ホームの画面が表示される
2. 画面の上部の「Business」を押す。
   - 想定結果: 「Agreements」のタブがある画面が表示される
3. 「Agreements」のタブの「Paid Apps」の行を確かめる。
   - 想定結果: 「View and Agree to Terms」が表示される。表示されない場合は、同意済みか確かめて、ここで終える
4. 「View and Agree to Terms」を押す。
   - 想定結果: 契約の条件か、確認コードの入力欄が表示される
5. 確認コードを求められた場合は、二要素認証の確認コードを入力する。
   - 想定結果: 契約の条件が表示される
6. 条件を読み、「Agree」を押す。押すと同意になり、取り消せない。
   - 想定結果: 契約に同意した状態になる

## 税の情報の入力 (アカウントで初回のみ)

有料アプリ契約に同意してから行う ([Apple の英語の説明](https://developer.apple.com/help/app-store-connect/manage-tax-information/provide-tax-information))。

1. 「App Store Connect でアプリを開く」の手順 1 を行う。
   - 想定結果: ホームの画面が表示される
2. 画面の上部の「Business」を押す。
   - 想定結果: 「Agreements」のタブがある画面が表示される
3. 「Agreements」のタブの「Tax Forms」の欄を確かめる。
   - 想定結果: 入力する税の書類が表示される
4. 入力する税の書類が表示されていない場合は、「Tax Forms」の横の追加のボタン (+) を押す。
   - 想定結果: 追加する書類を選ぶメニューが表示される
5. 書類を追加する場合は、「Paid Apps」を選ぶ。
   - 想定結果: 追加できる税の書類が表示される
6. 書類を追加する場合は、書類にチェックを入れる。
   - 想定結果: チェックが付く
7. 書類を追加する場合は、「Add」を押す。
   - 想定結果: 書類が「Tax Forms」の欄に表示される
8. 書類の横の「Add Tax Info」を押す。
   - 想定結果: 入力の画面が表示される
9. 求められる情報を入力する。
   - 想定結果: 入力した内容が表示される
10. 内容を確かめて、「Submit」を押す。残りの書類がある場合は、手順 8 から 10 を繰り返す。
    - 想定結果: エラーが表示されずに送信が終わる

## 口座の情報の登録 (アカウントで初回のみ)

有料アプリ契約に同意してから行う。支払いの処理には、必要な税の書類の提出も要る ([Apple の英語の説明](https://developer.apple.com/help/app-store-connect/manage-banking-information/enter-banking-information))。

1. 「App Store Connect でアプリを開く」の手順 1 を行う。
   - 想定結果: ホームの画面が表示される
2. 画面の上部の「Business」を押す。
   - 想定結果: 「Agreements」のタブがある画面が表示される
3. 「Agreements」のタブの「Bank Accounts」の欄の「Add Bank Account」を押す。
   - 想定結果: 銀行の国または地域を選ぶ画面か、確認コードの入力欄が表示される
4. 確認コードを求められた場合は、二要素認証の確認コードを入力する。
   - 想定結果: 銀行の国または地域を選ぶ画面が表示される
5. 銀行の国または地域を選ぶ。
   - 想定結果: 選んだ国または地域が表示される
6. 「Next」を押す。
   - 想定結果: 口座の情報の入力欄が表示される
7. 口座の通貨、種類、銀行、口座番号などの必須の欄を入力する。
   - 想定結果: 入力した内容が表示される
8. 「Next」を押す。
   - 想定結果: 口座の名義人の入力欄が表示される
9. 口座の名義人の情報を、口座に登録されているとおりに入力する。
   - 想定結果: 入力した内容が表示される
10. 「Next」を押す。
    - 想定結果: 名義人の情報の入力が終わった状態になる
11. 「I have read and agree to the statement above」にチェックを入れる。
    - 想定結果: チェックが付く
12. 「Add」を押す。
    - 想定結果: 口座が登録される
13. 「Agreements」のタブで、有料アプリ契約の状態を確かめる。
    - 想定結果: 契約が有効になっている。有効でない場合は、表示される不足の情報を入力する

## アプリ内課金の商品の作成 (初回のみ)

非消耗型の商品を作る。審査への提出は、「商品の審査への追加」で行う。

1. 「App Store Connect でアプリを開く」の手順を行う。
   - 想定結果: アプリの画面が表示される
2. 左のメニューの「Monetization」の下の「In-App Purchases」を押す。
   - 想定結果: アプリ内課金の商品の一覧が表示される
3. 追加のボタン (+) を押す。
   - 想定結果: 商品の種類を選ぶ表示が出る
4. 「Non-Consumable」を選ぶ。
   - 想定結果: 「Reference Name」と「Product ID」の入力欄が表示される
5. 「Reference Name」に `{{管理用の名前}}` を入力する。64 文字以内で自分で決める。審査を受けずに、いつでも変えられる。
   - 想定結果: 入力した値が表示される
6. 「Product ID」に `{{商品の ID}}` を入力する。使える文字は英数字、ハイフン、ピリオド、アンダースコアで、100 文字までである ([Apple の英語の説明](https://developer.apple.com/help/app-store-connect/reference/in-app-purchases-and-subscriptions/in-app-purchase-information))。
   - 想定結果: 入力した値が表示される
7. 「Create」を押す。
   - 想定結果: 商品の画面が表示され、状態が「Prepare for Submission」になる
8. 「Price Schedule」の「Add Pricing」を押す。
   - 想定結果: 基準の国・地域を選ぶ画面が表示される
9. 基準の国・地域で「Japan」を選ぶ。
   - 想定結果: 「Japan」が表示される
10. 価格で `{{価格}}` を選ぶ。
    - 想定結果: 選んだ価格が表示される
11. 「Next」を押す。
    - 想定結果: 他の国・地域の価格の一覧が表示される
12. 「Next」を押す。
    - 想定結果: 価格の変更の確認の画面が表示される
13. 「Confirm」を押す。
    - 想定結果: 「Price Schedule」に選んだ価格が表示される
14. 「Availability」の「Set Up Availability」を押す。
    - 想定結果: 国と地域を選ぶ画面が表示される
15. `{{提供する国と地域}}` を選ぶ。
    - 想定結果: 選んだ国と地域にチェックが付く
16. 「Done」を押す。
    - 想定結果: 「Availability」に選んだ国と地域が表示される
17. 「Localization」の「Add Localization」を押す。
    - 想定結果: 言語・表示名・説明を入力する画面が表示される
18. 言語で「Japanese」を選ぶ。
    - 想定結果: 「Japanese」が表示される
19. 「Display Name」に `{{表示名}}` を入力する。2 文字から 30 文字で書く。
    - 想定結果: 入力した値が表示される
20. 「Description」に `{{説明}}` を入力する。45 文字以内で書く。
    - 想定結果: 入力した値が表示される
21. 「Save」を押す。
    - 想定結果: 「Localization」に「Japanese」の行が表示される
22. 「App Review Screenshot」に `{{審査用のスクリーンショット}}` を追加する。置き換える値は、売るものが分かる画面の画像である。サンドボックスでの確認だけが目的の場合は、空の画像でもよい。審査にだけ使われ、App Store には表示されない。
    - 想定結果: 追加した画像が表示される
23. 「Save」を押す。
    - 想定結果: エラーが表示されずに保存が終わる

## 商品の審査への追加 (初回のみ)

最初の提出では、アプリ内課金の商品を、アプリの審査と同じ提出物に入れて送る。[TestFlight の配布と App Store の審査への提出](release.md) の「審査への提出」で、ビルドを選んで保存した後、アプリの「Add for Review」を押す前に行う。

始める前に、次を終えてある。

- 「アプリ内課金の商品の作成 (初回のみ)」
- 審査に出すビルドを、提出するアプリのバージョンに選んで保存してある

1. 「App Store Connect でアプリを開く」の手順を行う。
   - 想定結果: アプリの画面が表示される
2. 左のメニューの「Monetization」の下の「In-App Purchases」を押す。
   - 想定結果: アプリ内課金の商品の一覧が表示される
3. 商品 `{{商品の ID}}` を押す。
   - 想定結果: 商品の画面が表示される
4. 「Add for Review」を押す。
   - 想定結果: 追加先の提出物を選ぶ画面が表示される
5. 下書きの提出物がある場合はその提出物を、無い場合は「Create New Submission」を選ぶ ([Apple の説明](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-in-app-purchase))。
   - 想定結果: 商品が選んだ提出物に追加される
6. プラットフォームとアプリのバージョンを選ぶ画面が表示された場合は、「iOS」と提出するバージョンを選ぶ。表示されなかった場合は、何もしない。
   - 想定結果: 選んだバージョンの提出物に商品が入る

この後、[TestFlight の配布と App Store の審査への提出](release.md) の「審査への提出」の残りの手順で、同じ提出物を送る。
