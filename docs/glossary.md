# 用語集

記事に出てきた用語を、英字はアルファベット順、日本語は五十音順に並べました。「Docker でいうと」列は、近い概念があるものだけ書いています。

| 用語 | 意味 | Docker でいうと |
| --- | --- | --- |
| ClusterIP | クラスタ内部だけで使える Service の種類。既定値 | Compose の内部ネットワーク |
| ConfigMap | 設定値や設定ファイルを保存し、Pod に渡すリソース | `environment:`、設定ファイルのバインドマウント |
| containerd | ノード上で実際にコンテナを動かすコンテナランタイム | Docker Engine の内部でも使われている |
| Context（コンテキスト） | kubectl がどのクラスタ・ユーザー・Namespace を使うかの組み合わせ | `docker context` |
| Deployment | Pod の数を保ち、ローリングアップデートを行うリソース | Compose の `services:` 1つ分 |
| EndpointSlice | Service の振り分け先（Pod の IP 一覧）を持つリソース。自動で作られる | — |
| etcd | クラスタの全状態を保存する分散キーバリューストア | — |
| Events | リソースに起きた出来事の記録。`kubectl describe` の末尾に出る | `docker events` |
| kind | Docker コンテナをノードに見立てて動かす、ローカル用 Kubernetes | — |
| kube-apiserver | クラスタへの操作をすべて受け付ける窓口 | Docker デーモンの API |
| kube-controller-manager | 望む状態と現状の差を埋めるコントローラーの集合 | — |
| kube-proxy | 各ノードで Service 宛の通信を Pod に転送する仕組み | `-p` のポート転送 |
| kube-scheduler | 新しい Pod をどのノードに置くか決める部品 | — |
| kubectl | Kubernetes を操作するコマンドラインツール | `docker` コマンド |
| kubelet | 各ノードで Pod を起動・監視するエージェント | — |
| LoadBalancer | クラウドのロードバランサーを作って外部公開する Service の種類 | — |
| Manifest（マニフェスト） | リソースの望む状態を書いた YAML ファイル | `compose.yaml` |
| Namespace | クラスタ内のリソースを分ける仕切り | Compose のプロジェクト名 |
| Node（ノード） | クラスタを構成するマシン（物理 / VM）。kind では Docker コンテナ | Docker ホスト |
| NodePort | 各ノードのポート（30000〜32767）で公開する Service の種類 | `-p 30080:80` |
| OCI イメージ | コンテナイメージの標準形式。Docker で作ったイメージもこれ | Docker イメージ |
| OOMKilled | メモリが limits を超えて強制終了された状態 | `--memory` 超過での終了 |
| PersistentVolumeClaim（PVC） | 永続ストレージを「これだけ欲しい」と要求するリソース | 名前付きボリューム |
| Pod | コンテナを動かす最小単位。中のコンテナは IP を共有する | コンテナ（1個以上） |
| Probe（liveness / readiness） | コンテナの健全性チェック。失敗時に再起動、または振り分け対象から除外する | `healthcheck:` |
| ReplicaSet | あるバージョンの Pod を指定数保つリソース。Deployment が自動で作る | — |
| replicas | 動かしたい Pod の数 | `deploy.replicas` / `--scale` |
| requests / limits | CPU ・メモリの予約量と上限 | `--cpus` / `--memory` |
| Rollout / Rollback | 新バージョンへの切り替えと、その巻き戻し | — |
| Secret | パスワードや API キーを渡すリソース。中身は base64 で暗号化ではない | Docker / Compose の `secrets` |
| selector | ラベルの条件で対象の Pod を選ぶ指定 | — |
| Service | ラベルで選んだ Pod 群に、固定の IP と DNS 名を与えて振り分けるリソース | サービス名での名前解決 + `ports:` |
| StorageClass | PVC の要求に応じて実際のストレージを用意する方法の定義 | ボリュームドライバー |
| ラベル（label） | リソースに付ける `key=value` のタグ。紐付けや検索に使う | `--label` |
| リコンサイルループ | 望む状態と現状を比べ、差を埋め続ける仕組み | — |
| ローリングアップデート | 新しい Pod を少しずつ増やし、古い Pod を少しずつ減らす無停止更新 | — |
| コントロールプレーン | クラスタ全体を管理する部品群（API server、etcd など） | — |
| セルフヒーリング | 消えたり壊れたりした Pod を自動で作り直すこと | `restart: always`（より強力） |
| 宣言的管理 | 手順ではなく「望む状態」を書いて渡す管理方法 | `docker compose up` |
