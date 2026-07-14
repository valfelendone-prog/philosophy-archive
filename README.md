# 哲学・原典分析アーカイブ — サイトビルド設定

Obsidianフォルダ `../20260711` のMarkdownを [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) でWebサイトに変換するプロジェクトです。

## 使い方

```powershell
# プレビュー (http://127.0.0.1:8000)
python -m mkdocs serve

# GitHub Pagesへ公開
python -m mkdocs gh-deploy
```

必要パッケージ: `pip install mkdocs-material mkdocs-roamlinks-plugin`
