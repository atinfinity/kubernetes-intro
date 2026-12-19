# Docker経験者のためのKubernetes入門（演習付き）

Docker を日常的に使っている人向けの、手を動かして学ぶ Kubernetes 入門です。

**サイト:** https://atinfinity.github.io/kubernetes-intro/

## ローカルでプレビューする

```bash
pip install zensical
zensical serve
```

http://localhost:8000 で確認できます。

## 構成

- `docs/` … 記事本文（Markdown）と図
- `zensical.toml` … サイト設定とナビゲーション
- `.github/workflows/docs.yml` … `main` への push で GitHub Pages にデプロイ
