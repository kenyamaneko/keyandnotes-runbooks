# GitHub Pages の有効化

## 目的

ワークフローがテストケースカタログなどを GitHub Pages に公開できるようにする。設定しないと、公開のデプロイが失敗する。

## 始める前に必要なもの

- 対象のリポジトリの管理者である
- 公開するワークフローがリポジトリにある

## 注意書き

- 想定結果にならないときは、表示されたエラーの原因を直して、同じ手順を実行し直す

## 手順

リポジトリで 1 回だけ行う。

1. GitHub のリポジトリで、「Settings」の「Pages」を開く。
   - 想定結果: 「GitHub Pages」の画面が開く
2. 「Build and deployment」の「Source」で、「GitHub Actions」を選ぶ。
   - 想定結果: 「Source」が「GitHub Actions」になっている
