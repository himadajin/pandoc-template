Markdown から単一 HTML を生成する pandoc + CSS のリポジトリ。

## ビルドと確認

- `make` — `index.md` から `dist/index.html` を生成。変更後はこれでビルドが通ることを確認する
- `make serve` — http://localhost:8000 でプレビュー(要 uv)

## 規約

- 色・サイズ・フォントは `css/style.css` にハードコードしない。まず `css/variables.css` にトークンを定義し、`var()` で参照する
- CSS ファイルを追加したら Makefile の `CSS :=` に追記する(`--css` フラグと依存関係の両方を駆動している)
