# main ブランチの保護

## 目的

`main` へのマージに、ステータスチェックの成功を必須にする。

## 始める前に必要なもの

- 対象のリポジトリの管理者である
- サインイン済みの GitHub CLI (`gh`)
- プライベートのリポジトリでは、ルールセットを使えるプラン ([公式の説明](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) で確認する)
- 入力する値
  - `{{オーナー}}`、`{{リポジトリ名}}`: GitHub のリポジトリの URL で確認する
  - `{{ステータスチェックの名前}}`: アプリのリポジトリの固有ルールで確認する

## 注意書き

- 設定した後は、ステータスチェックが成功していないコミットを `main` に直接プッシュできない。最初のプッシュが済んでから行う
- コマンドがエラーを表示したら、エラーの内容に従って原因を直し、同じコマンドを実行し直す

## 手順

コマンドは、どのフォルダで実行してもよい。

1. 既定のブランチのルールセットを作る。必須にするステータスチェックが複数あるときは、`{"context":"{{ステータスチェックの名前}}"}` をコンマで区切って並べる。

   ```sh
   gh api --method POST repos/{{オーナー}}/{{リポジトリ名}}/rulesets --input - <<'JSON'
   {
     "name": "main",
     "target": "branch",
     "enforcement": "active",
     "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
     "rules": [
       {
         "type": "required_status_checks",
         "parameters": {
           "strict_required_status_checks_policy": false,
           "required_status_checks": [{"context":"{{ステータスチェックの名前}}"}]
         }
       }
     ]
   }
   JSON
   ```

   - 想定結果: `"enforcement":"active"` を含む JSON が表示される
2. `https://github.com/{{オーナー}}/{{リポジトリ名}}/settings/rules` を開く。
   - 想定結果: ルールセットの一覧に `main` が表示される
