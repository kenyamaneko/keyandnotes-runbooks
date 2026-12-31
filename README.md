# keyandnotes-runbooks

複数のアプリとリポジトリで使う手順書を置くリポジトリ。アプリごとの値は、手順書の `{{...}}` に置き換えて使う。

## 目的から探す

手順書は左から順に使う。使わないサービスの手順書は飛ばす。

| 目的 | 手順書の順番 |
|---|---|
| iOS のアプリを初めて公開する | [プライバシーポリシー](web/privacy-policy.md)、[初回の設定](app-store/initial-setup.md)、[アプリ内課金](app-store/in-app-purchase.md)、[RevenueCat](sdk/revenuecat.md)、[Sentry](sdk/sentry.md)、[購入の確認](purchase-check/ios.md)、[配布と審査への提出](app-store/release.md)、[AdMob](sdk/admob.md) |
| Android のアプリを初めて公開する | [プライバシーポリシー](web/privacy-policy.md)、[初回の設定](google-play/initial-setup.md)、[アプリ内課金](google-play/in-app-purchase.md)、[RevenueCat](sdk/revenuecat.md)、[Sentry](sdk/sentry.md)、[リリース](google-play/release.md) (内部テストの配布の後に[購入の確認](purchase-check/android.md))、[AdMob](sdk/admob.md) |
| 公開したアプリを運用する | [App Store の公開後の運用](app-store/after-release.md)、[Google Play の公開後の運用](google-play/after-release.md) |
| Cloudflare に初めてデプロイする | [API トークン](services/cloudflare-api-token.md)、[wrangler の認証とシークレット](cloudflare/worker.md)、[Terraform](cloudflare/terraform.md)、[D1](cloudflare/d1.md)、[GitHub の変数とシークレット](github/actions-settings.md)、[バージョンタグと本番デプロイ](github/release.md) |
| Google Cloud に初めてデプロイする | [プロジェクトの準備](google-cloud/project.md)、[Terraform](google-cloud/terraform.md)、[シークレット](google-cloud/secrets.md)、[GitHub の変数とシークレット](github/actions-settings.md)、[バージョンタグと本番デプロイ](github/release.md) |

次の作業は、表の順番と別のときに行う。

- AdMob の「欧州の規制に関するメッセージの公開」は、審査に提出する前に行う。「アプリストアの詳細の登録」と「app-ads.txt の確認」は、初回のリリースではストアで公開した後に行う
- Google Play の「アプリのコンテンツの申告 (初回のみ)」は、購入で使える機能があるアプリでは、アプリ内課金の「審査用のプロモーション コードの作成」の後に行う

## ドキュメント

| ドキュメント | 内容 |
|---|---|
| [App Store の初回の設定](app-store/initial-setup.md) | 署名、アプリの作成、掲載情報、価格と配信する国、プライバシーの回答 |
| [App Store のアプリ内課金の設定](app-store/in-app-purchase.md) | 有料アプリ契約、税と口座、商品の作成と審査への追加 |
| [TestFlight の配布と審査への提出](app-store/release.md) | アーカイブ、内部テスト、審査への提出 |
| [App Store の公開後の運用](app-store/after-release.md) | 段階的公開の一時停止、クラッシュ数、レビュー、優先審査 |
| [Google Play の初回の設定](google-play/initial-setup.md) | 署名の鍵、アプリの作成、申告、掲載情報、配信する国 |
| [Google Play のアプリ内課金の設定](google-play/in-app-purchase.md) | お支払いプロファイル、アイテムの作成、プロモーション コード |
| [Google Play のリリース](google-play/release.md) | 内部テスト、クローズド テスト、製品版の公開 |
| [Google Play の公開後の運用](google-play/after-release.md) | 段階的公開の引き上げと中止、クラッシュ率、レビュー |
| [RevenueCat](sdk/revenuecat.md) | プロジェクト、鍵、商品、サーバー通知、申告の回答 |
| [AdMob](sdk/admob.md) | 欧州の規制のメッセージ、ストアの登録、app-ads.txt、申告の回答 |
| [Sentry](sdk/sentry.md) | プロジェクト、トークン、クラッシュへの対応、申告の回答 |
| [iOS の購入の確認](purchase-check/ios.md) | サンドボックスでの購入と引き継ぎ |
| [Android の購入の確認](purchase-check/android.md) | ライセンス テスターでの購入と引き継ぎ |
| [プライバシーポリシーの更新と公開](web/privacy-policy.md) | keyandnotes.com のポリシーの更新 |
| [Android の開発環境](dev/android.md) | JDK、Android SDK、エミュレーター、実機の設定、1Password CLI、リリースビルド |
| [iOS のシミュレータと実機](dev/ios.md) | 共有のシミュレータ、デベロッパモード、Xcode のワークスペースと Apple Account |
| [React Native のアプリの実行](dev/react-native.md) | シミュレータ、エミュレーター、Android の実機 |
| [Expo のネイティブプロジェクトの生成](dev/expo.md) | iOS と Android の prebuild |
| [Node.js の依存の導入](dev/node.md) | 依存パッケージ、Playwright のブラウザ |
| [Python の仮想環境](dev/python.md) | 仮想環境の作成と依存の導入 |
| [Firebase のエミュレーターが使う Java](dev/firebase-emulator.md) | Java の導入 |
| [CI 用の Mac ランナー](dev/mac-runner.md) | 自前のランナーの登録 |
| [Unity のプロジェクト](dev/unity.md) | プロジェクトの作成と実機での実行 |
| [Google Cloud のプロジェクトの準備](google-cloud/project.md) | ログイン、プロジェクト、課金、API |
| [Terraform](google-cloud/terraform.md) | 状態ファイル用バケット、初回の適用、反映 |
| [Secret Manager](google-cloud/secrets.md) | 値の登録と確認 |
| [切り戻しと緊急停止](google-cloud/rollback.md) | Cloud Run、Firebase Hosting |
| [Cloud Run のジョブの手動の実行とログ](google-cloud/cloud-run-job.md) | ジョブの実行、Logs Explorer |
| [サービス アカウントへのロールの付与](google-cloud/iam.md) | 手でのロールの付与 |
| [Data Studio での可視化](google-cloud/data-studio.md) | BigQuery のテーブルの接続 |
| [Firestore のバックアップと復旧](google-cloud/firestore-backup.md) | export と import |
| [Google でのログインとテストユーザー](google-cloud/firebase-auth.md) | Firebase Authentication |
| [Firebase Hosting の独自ドメイン](google-cloud/hosting-domain.md) | DNS のレコードの登録、接続の確認 |
| [Slack の通知チャネル](google-cloud/slack-alert.md) | Cloud Monitoring のアラートの通知先 |
| [Google Cloud の調査と環境変数の一時的な変更](google-cloud/monitoring.md) | ダッシュボード、ログ、費用、Cloud Run の環境変数と認証付きの呼び出し |
| [GitHub の変数とシークレット](github/actions-settings.md) | Environments、変数、シークレット |
| [ワークフローの手動の実行と結果の確認](github/workflow.md) | GitHub Actions |
| [リポジトリのクローン](github/clone.md) | クローン |
| [手元で打つバージョンタグ](github/tag.md) | タグを手で打つアプリのタグ |
| [変更の Pull Request とマージ](github/pull-request.md) | ブランチの作成、コミット、マージ |
| [main ブランチの保護](github/ruleset.md) | 必須のステータスチェック |
| [GitHub Pages](github/pages.md) | 有効化 |
| [バージョンタグと本番デプロイ](github/release.md) | 最初のタグ、本番デプロイ、再実行 |
| [wrangler の認証と Worker のシークレット](cloudflare/worker.md) | ログイン、環境変数、Worker のシークレット |
| [Cloudflare の Terraform](cloudflare/terraform.md) | R2 の状態ファイル用バケット、適用 |
| [D1](cloudflare/d1.md) | マイグレーション、復元 |
| [Upstash の Redis](services/upstash-redis.md) | データベースの作成、接続文字列 |
| [Cloudflare の API トークン](services/cloudflare-api-token.md) | API トークンと R2 のトークン |
| [Slack のアプリ](services/slack-app.md) | Webhook、Bot Token、署名シークレット |
| [Anthropic の API キー](services/anthropic-api-key.md) | API キーの発行 |
| [Stripe の Webhook](services/stripe-webhook.md) | Webhook エンドポイントと署名シークレット |
| [Stripe のシークレットキー](services/stripe-api-key.md) | サンドボックスと本番環境のキー |
| [Stripe の定期支払いの設定](services/stripe-billing.md) | 支払いの再試行、カスタマーポータル |
| [Resend の送信元のドメインと API キー](services/resend.md) | 送信元のドメインと API キー |
| [Resend の Webhook](services/resend-webhook.md) | Webhook と署名シークレット |
| [Kaggle](services/kaggle.md) | API トークン、コンペのルールへの同意、通知 |
| [Gmail のフィルタ](services/gmail-filter.md) | 条件に合うメールへのラベル |
| [Google Apps Script](services/apps-script.md) | プロジェクト、同意画面、トリガー |
