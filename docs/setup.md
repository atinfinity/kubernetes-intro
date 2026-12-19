# 演習0: ローカルクラスタを作る

この記事では **kind（Kubernetes in Docker）** を使います。名前のとおり「Dockerコンテナ1個を1ノードとして動かす」ツールで、複数ノード構成も数十秒で作れます。minikube や Docker Desktop 内蔵の Kubernetes でも大半の演習は動きます。

## 手順1: kind と kubectl を入れる

```bash
# macOS / Linux（Homebrew）
brew install kind kubectl

# Windows（winget）
winget install Kubernetes.kind Kubernetes.kubectl

# 確認
kind version
kubectl version --client
```

## 手順2: 設定ファイルを書く

コントロールプレーン1台 + ワーカー2台で、後の演習用にポート 30080 をホストに公開します。`kind-config.yaml` として保存してください。

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080
        hostPort: 30080
  - role: worker
  - role: worker
```

## 手順3: クラスタを起動する

```bash
kind create cluster --name intro --config kind-config.yaml
kubectl cluster-info --context kind-intro
kubectl get nodes
```

!!! success "確認ポイント"

    `kubectl get nodes` で `intro-control-plane`、`intro-worker`、`intro-worker2` の3台が `Ready` になれば成功です（数十秒かかることがあります）。

!!! tip "チャレンジ"

    `docker ps` を実行してみましょう。ノードの正体がただのDockerコンテナだと分かります。`docker exec -it intro-worker crictl ps` でノード内のコンテナも覗けます。

片付けは、記事を最後まで終えてから `kind delete cluster --name intro` です。
