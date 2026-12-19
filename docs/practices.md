# 実務で必ず使う4つの設定

ここまでの演習でも動きますが、実務の YAML にはほぼ必ず次の4つが入ります。

## Namespace: クラスタ内の仕切り

チームや環境ごとにリソースを分けるフォルダのようなものです。指定しなければ `default` が使われます。別の Namespace の Service には `サービス名.Namespace名` で届きます。

```bash
kubectl create namespace demo
kubectl get pods -n demo          # -n で Namespace を指定
kubectl get pods -A               # 全 Namespace
kubectl config set-context --current --namespace=demo   # 既定を切り替え
```

## ラベル: すべてをつなぐ接着剤

Deployment → Pod、Service → Pod の紐付けはすべてラベルでした。検索にも使えます。

```bash
kubectl get pods -l app=web --show-labels
kubectl label pod <Pod名> tier=frontend
```

## Probe: 「動いている」と「使える」を分ける

プロセスが生きていても、応答できない状態はあります。Probe を設定すると Kubernetes が定期的に確かめます。

- **readinessProbe:** 失敗中は Service の振り分け先から外す（起動直後や高負荷時にトラフィックを送らない）
- **livenessProbe:** 失敗が続くとコンテナを再起動する（ハングアップからの復旧）

## resources: CPU とメモリの予約と上限

- **requests:** これだけ確保してほしい量。scheduler はこの値で置き場所を決める
- **limits:** これ以上使わせない量。メモリを超えると OOMKilled で再起動される

resources と Probe を入れたコンテナ定義はこうなります（`cpu: 100m` は 0.1 コアです）。

```yaml
      containers:
        - name: nginx
          image: nginx:1.27
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              memory: 128Mi
          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10
```

!!! example "ミニ演習"

    readinessProbe の `path` を存在しない `/nope` にして apply すると、どうなるでしょう。`kubectl get pods` の READY 列と、ローリングアップデートが途中で止まる様子を観察してください。古い Pod が残るのでサービスは止まりません。最後に `kubectl rollout undo` で戻します。
