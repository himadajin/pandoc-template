# pandoc-template

Markdown からスタイル付きの単一 HTML を生成する自分用 pandoc セットアップ。
pandoc 標準の HTML5 テンプレートに自作 CSS を適用し、`--embed-resources` で 1 ファイルにまとめる。

## 前提ツール

- pandoc(CI は 3.9 を使用)
- make
- uv(`make serve` でのプレビュー用)

## 使い方

```sh
make        # index.md → dist/index.html を生成
make serve  # http://localhost:8000 でプレビュー
make clean  # dist/ を削除
```

## 構成

- `index.md` — 原稿(Markdown 記法のサンプルを兼ねる)
- `css/variables.css` — デザイントークン(色・フォント・サイズ)
- `css/style.css` — トークンを参照するスタイル本体

main に push すると GitHub Actions が GitHub Pages に自動デプロイする。
