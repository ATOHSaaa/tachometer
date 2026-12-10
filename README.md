# Tachometer

ブラウザ上でテキストを書きながら、執筆速度（文字/分）・目標までの残り時間・進捗をリアルタイムに表示するシンプルな執筆メーターです。

## 公開URL・デモ

- **GitHub Pages（公開中）**: [https://atohsaaa.github.io/tachometer/](https://atohsaaa.github.io/tachometer/)  
  - `main` ブランチのルート（`index.html`）から配信（GitHub Pages API で確認）

## 主な機能

- **執筆速度の表示** — 直近5分間の入力履歴から、文字数/分を算出して表示します。
- **目標文字数** — ダッシュボードの「目標」欄で数値を変更できます（初期値は 1000 文字）。
- **ゴールまでの目安** — 現在の速度から、目標達成までの残り時間（分）を表示します。達成時は `GOAL` と表示されます。
- **進捗（%）** — 目標に対する現在の文字数の割合を表示します。
- **オートセーブ** — 入力内容をブラウザの `localStorage`（キー: `speed-gauge-content`）に自動保存し、次回アクセス時に復元します。
- **リセット** — フッターの「リセット」で内容と保存データを消去できます（確認ダイアログあり）。
- **視覚的フィードバック** — 入力が止まったり速度が低いときは画面が暗くなり、高速執筆時はエディタ周りが光る演出があります。

## 使い方

1. 上記 [公開デモ](https://atohsaaa.github.io/tachometer/) を開くか、ローカルで `index.html` をブラウザで開きます。
2. テキストエリアに執筆を開始します。削除や編集も自由に行えます。
3. 上部のダッシュボードで速度・進捗・ETA を確認し、必要に応じて目標文字数を調整します。

## ローカルでの動かし方

このリポジトリにはビルドツールや `package.json` は含まれていません。静的ファイルとして配信するだけで動作します。

**方法1 — ファイルを直接開く**

```bash
# リポジトリを clone したディレクトリで
xdg-open index.html   # Linux
open index.html       # macOS
```

**方法2 — 簡易HTTPサーバーで開く（推奨）**

一部のブラウザでは `file://` より HTTP 経由の方が安定します。

```bash
# Python 3 が入っている場合
python3 -m http.server 8000
# ブラウザで http://localhost:8000/ を開く
```

## 使っている技術

- HTML / CSS / JavaScript（フレームワーク・ビルドなし）
- ブラウザ API: `localStorage`

## 作者

伊藤祥太（あとーす）  
- Web: https://atohs.me  
- X: [@atohsaaa](https://x.com/atohsaaa)