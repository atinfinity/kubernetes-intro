# Deployment: 数を守り、無停止で更新する

実務で Pod を直接作ることはほぼなく、**Deployment** を使います。Deployment は「この Pod を N 個」という望む状態を持ち、下の3つを自動でやります。

- **自己修復:** Pod が消えたら作り直す
- **スケール:** `replicas` を変えるだけで増減する
- **ローリングアップデート:** 新イメージの Pod を少しずつ増やし、古い Pod を少しずつ減らす

内部では Deployment → ReplicaSet → Pod の3段構造になっています。ReplicaSet は「あるバージョンの Pod を N 個保つ」担当で、更新のたびに Deployment が新しい ReplicaSet を作って切り替えます。普段触るのは Deployment だけで構いません。

<figure markdown="span">
  ![更新中は新旧の ReplicaSet が並び、Pod が少しずつ入れ替わる](images/rolling-update.png)
  <figcaption>ローリングアップデート途中の Deployment · 旧 ReplicaSet と新 ReplicaSet</figcaption>
</figure>

上は nginx:1.27 から 1.28 への更新途中の様子です。完了すると旧 ReplicaSet は Pod 0 個で残り、`rollout undo` の際に再利用されます。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web          # このラベルの Pod を管理する
  template:             # ここから下は Pod の定義と同じ
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

`selector.matchLabels` と `template.metadata.labels` は必ず一致させます。Deployment は名前ではなくラベルで自分の Pod を見分けます。

## 演習2: 壊して、増やして、更新する

ターミナルをもう1つ開き、`kubectl get pods -w` を流しっぱなしにしておくと、変化がリアルタイムで見えます。

1. 上の YAML を `deploy.yaml` として保存し、`kubectl apply -f deploy.yaml`
2. `kubectl get deploy,rs,pods` で Deployment・ReplicaSet・Pod 3個の親子関係を確認する（Pod 名に ReplicaSet 名が含まれています）
3. **自己修復:** `kubectl delete pod <Pod名を1つ>` を実行し、すぐ新しい Pod が生まれるのを見る
4. **スケール:** `kubectl scale deployment web --replicas=5` で 5 個に増やす。`-o wide` でワーカー2台に分散したか確認する
5. **更新:** `kubectl set image deployment/web nginx=nginx:1.28` を実行し、`kubectl rollout status deployment/web` で完了を待つ
6. `kubectl get rs` で ReplicaSet が2つ（旧: 0個、新: 5個）になったことを確認する
7. **ロールバック:** `kubectl rollout history deployment/web` で履歴を見て、`kubectl rollout undo deployment/web` で 1.27 に戻す

!!! success "確認ポイント"

    手順4・5 は命令的な操作なので、`deploy.yaml` と実際の状態がずれます。実務では YAML を書き換えて `kubectl apply` するのが基本で、YAML を Git で管理します。

!!! tip "チャレンジ"

    `deploy.yaml` の `replicas` を 2、image を `nginx:1.28` に書き換えてから、apply の前に `kubectl diff -f deploy.yaml` で差分を確かめてください。その後 apply して、YAML どおりになることを確認します。
