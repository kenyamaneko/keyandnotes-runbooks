# Stripe の定期支払いの設定

## 目的

定期支払いに失敗したときの再試行と、ユーザーがカードを更新する画面 (カスタマーポータル) を設定する。

## 始める前に必要なもの

- 設定を変えられる権限の Stripe のアカウント
- 入力する値。次の値は、アプリのリポジトリの手順書で確認する
  - `{{再試行の期間}}`: 「Smart Retries」の「within」の選択肢 (例: `1 week`)
  - `{{すべて失敗したときの扱い}}`: 「If all retries for a payment fail,」の選択肢 (例: `cancel the subscription`)

## 注意書き

- 設定は、同じ Stripe のアカウントを使うすべてのサービスに効く。ほかのサービスと共用しているアカウントでは、変える前に影響を確かめる
- サンドボックスと本番環境は、設定が別である。環境ごとに行う
- 画面の言葉は、英語の表示のものである
- 想定結果にならないときは、画面が表示するエラーの内容に従って原因を直し、同じ操作をやり直す

## 支払いの再試行の設定

1. ブラウザで、サンドボックスは `https://dashboard.stripe.com/test/revenue_recovery/retries`、本番環境は `https://dashboard.stripe.com/revenue_recovery/retries` を開く。
   - 想定結果: 「Revenue recovery」の「Retries」のタブが表示される
2. 画面の下半分に Workbench が表示されているときは、右上の「×」で閉じる。
   - 想定結果: 「Card payments」が表示される
3. 「Card payments」の「Manage」を押す。
   - 想定結果: 「Manage subscription retries」が表示される
4. 「Smart Retries」の「within」で `{{再試行の期間}}` を選ぶ。
   - 想定結果: 「within」に、選んだ期間が表示される
5. 「Save」を押す。
   - 想定結果: 「Manage subscription retries」が閉じる
6. 「Subscription status」の「If all retries for a payment fail,」で `{{すべて失敗したときの扱い}}` を選ぶ。すでに選ばれているときは、この手順を飛ばす。
   - 想定結果: 画面を開き直しても、`{{すべて失敗したときの扱い}}` と表示される

## カスタマーポータルでのカードの更新の許可

1. ブラウザで、サンドボックスは `https://dashboard.stripe.com/test/settings/billing/portal`、本番環境は `https://dashboard.stripe.com/settings/billing/portal` を開く。
   - 想定結果: 「Customer portal」の画面が表示される
2. 「Payment methods」を開く。
   - 想定結果: 「Let customers update their payment methods」が表示される
3. 「Let customers update their payment methods」をオンにする。
   - 想定結果: 「Let customers update their payment methods」がオンになっている
4. 「Save changes」を押す。
   - 想定結果: 画面を開き直しても、「Let customers update their payment methods」がオンになっている
