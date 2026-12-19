# Docker経験者のためのKubernetes入門

この記事を読み終えると、手元のPCにKubernetesクラスタを立て、自作のDockerイメージをWebアプリ+Redis構成でデプロイし、スケール・更新・障害復旧まで体験できます。所要時間は2〜3時間です。

**対象読者:** `docker build` / `docker run` / `docker compose` を日常的に使っているが、Kubernetesは触ったことがない、または雰囲気でしか知らない人。

**進め方:** 各章で概念を説明し、すぐに「演習」で手を動かします。演習には「確認ポイント」と、余裕がある人向けの「チャレンジ」が付いています。

**必要なもの:**

- Docker（Docker Desktop、OrbStack、Linux の Docker Engine など）
- メモリ 8GB 以上のPC（クラスタ用に 2〜4GB を使います）
- ターミナル

## 構成

| 章 | 内容 |
| --- | --- |
| [なぜKubernetesか](why-kubernetes.md) | Docker / Compose だけでは困ること、宣言的管理 |
| [アーキテクチャ概観](architecture.md) | コントロールプレーンとワーカーノード |
| [演習0: ローカルクラスタを作る](setup.md) | kind で3ノードのクラスタを用意する |
| [Pod](pod.md) | 演習1: Pod を動かして観察する |
| [Deployment](deployment.md) | 演習2: 自己修復・スケール・ローリングアップデート |
| [Service](service.md) | 演習3: Service でつなぐ |
| [ConfigMap と Secret](configmap-secret.md) | 演習4: 設定を差し替える |
| [実務で必ず使う4つの設定](practices.md) | Namespace・ラベル・Probe・resources |
| [総合演習](final-exercise.md) | 自作アプリ + Redis をデプロイする |
| [Docker との対応表](docker-mapping.md) | 対応表とトラブルシューティング |
| [用語集](glossary.md) | 記事に出てくる用語 |
| [逆引き kubectl コマンド集](cheatsheet.md) | 「〇〇したい」から引くコマンド表 |
