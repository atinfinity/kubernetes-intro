# Docker との対応表と、困ったときの調べ方

## Docker / Compose → Kubernetes 対応表

| Docker / Compose | Kubernetes | 補足 |
| --- | --- | --- |
| コンテナ | Pod | 1 Pod に複数コンテナも入れられる |
| `docker run` | Pod（実際は Deployment） | 数の維持・更新は Deployment |
| Compose の `services:` 1つ | Deployment + Service | 実体と入口が別リソース |
| `-p 8080:80` / `ports:` | Service（NodePort / LoadBalancer） | 開発中は `kubectl port-forward` でも可 |
| サービス名での名前解決 | Service の DNS 名 | `名前.Namespace.svc.cluster.local` |
| `-e` / `environment:` / `env_file:` | ConfigMap / Secret | env またはファイルで渡す |
| `-v` 名前付きボリューム | PersistentVolumeClaim | StorageClass が実体を用意する |
| `deploy.replicas` / `--scale` | `spec.replicas` | `kubectl scale` |
| `restart: always` | Deployment の自己修復 | ノード障害でも別ノードで復活 |
| `healthcheck:` | readinessProbe / livenessProbe | 役割が2つに分かれる |
| ネットワーク / プロジェクト名 | Namespace | 通信制限は NetworkPolicy |
| `docker logs` / `docker exec` | `kubectl logs` / `kubectl exec` | `-n` と `-c`（コンテナ名）を忘れずに |

## Pod が動かないときの調べ方

まず `kubectl get pods` の STATUS を見て、次に必ず `kubectl describe pod` の Events を読みます。たいてい原因はそこに書いてあります。

| STATUS | よくある原因 | 見るところ |
| --- | --- | --- |
| `Pending` | リソース不足で置き場がない、PVC が未確保 | `describe` の Events（FailedScheduling） |
| `ErrImagePull` / `ImagePullBackOff` | イメージ名・タグの誤り、認証切れ、kind への load 忘れ | `describe` の Events |
| `CrashLoopBackOff` | アプリが起動直後に異常終了している | `kubectl logs <Pod> --previous` |
| `Running` だが READY `0/1` | readinessProbe が失敗している | `describe` の Events（Unhealthy） |
| `OOMKilled` | メモリが limits を超えた | `describe` の Last State |
| 動いているのに Service で届かない | selector とラベルの不一致、ポート違い | `kubectl get endpointslices` が空でないか |

## 次に学ぶとよいもの

- **Ingress / Gateway API:** 1つの入口からパスやホスト名で複数 Service に振り分ける
- **StatefulSet と PersistentVolume:** DB のように状態を持つアプリの扱い
- **HorizontalPodAutoscaler:** CPU 使用率などで replicas を自動調整する（metrics-server が必要）
- **Helm / Kustomize:** 環境ごとの YAML の差分を管理する
- **マネージドサービス:** EKS、GKE、AKS ではコントロールプレーンの運用を任せられる

公式ドキュメント（[kubernetes.io/ja](https://kubernetes.io/ja/docs/home/)）には日本語版もあります。各フィールドの意味は `kubectl explain` でも引けます。
