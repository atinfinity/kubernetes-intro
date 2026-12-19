# 総合演習: 自作アプリ + Redis をデプロイする

アクセス数を Redis に数える小さな Flask アプリを、自分で `docker build` して Kubernetes に載せます。これまでの Deployment・Service・ConfigMap・Probe・Namespace をすべて使います。

Compose なら、だいたいこう書く構成です。これを Kubernetes に置き換えるのがゴールです。

```yaml
services:
  counter:
    build: .
    ports: ["8080:8000"]
    environment:
      GREETING: Hello
    deploy:
      replicas: 3
  redis:
    image: redis:7
```

完成すると、クラスタの中は次のようになります。

<figure markdown="span">
  ![外からの通信は NodePort → counter Pod → redis の順に流れる](images/final-app.png)
  <figcaption>総合演習の完成形 · Service 2つ、Pod 4つ、ConfigMap 1つ</figcaption>
</figure>

## 準備: 前の演習を片付ける

NodePort 30080 を使い回すので、先に削除します。

```bash
kubectl delete deployment,service web -n default
kubectl delete configmap web-config -n default
kubectl delete secret web-secret -n default
```

## 手順1: アプリを作ってイメージをクラスタに入れる

作業フォルダに次の3つを作ります。

`app.py`

```python
import os
import socket

import redis
from flask import Flask

app = Flask(__name__)
r = redis.Redis(host=os.environ.get("REDIS_HOST", "redis"), port=6379)


@app.route("/")
def index():
    count = r.incr("hits")
    greeting = os.environ.get("GREETING", "Hello")
    return f"{greeting}! {count} 回目のアクセス (Pod: {socket.gethostname()})\n"


@app.route("/healthz")
def healthz():
    return "ok"
```

`requirements.txt`

```text
flask
redis
```

`Dockerfile`

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
CMD ["python", "-m", "flask", "--app", "app", "run", "--host=0.0.0.0", "--port=8000"]
```

ビルドして、kind のノードにイメージを直接コピーします。本物のクラスタでは代わりにレジストリ（Docker Hub、ECR、GHCR など）へ push します。

```bash
docker build -t counter:v1 .
kind load docker-image counter:v1 --name intro
```

## 手順2: マニフェストを書く

`k8s/redis.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7
          ports:
            - containerPort: 6379
---
apiVersion: v1
kind: Service
metadata:
  name: redis          # アプリはこの名前で接続する
spec:
  selector:
    app: redis
  ports:
    - port: 6379
```

`k8s/counter.yaml`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: counter-config
data:
  GREETING: Hello
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: counter
spec:
  replicas: 3
  selector:
    matchLabels:
      app: counter
  template:
    metadata:
      labels:
        app: counter
    spec:
      containers:
        - name: counter
          image: counter:v1
          ports:
            - containerPort: 8000
          envFrom:
            - configMapRef:
                name: counter-config
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              memory: 128Mi
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8000
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: counter
spec:
  type: NodePort
  selector:
    app: counter
  ports:
    - port: 80
      targetPort: 8000
      nodePort: 30080
```

## 手順3: デプロイして動作を確認する

```bash
kubectl create namespace counter
kubectl apply -n counter -f k8s/
kubectl get all -n counter

for i in $(seq 1 6); do curl -s localhost:30080; done
```

!!! success "確認ポイント"

    カウントは 1, 2, 3… と増え続け、末尾の Pod 名はバラけるはずです。複数の Pod が Service 経由で振り分けられ、状態は Redis に集約されていることが分かります。

## 手順4: 障害を起こす

1. `kubectl delete pod -n counter -l app=counter` でアプリの Pod を全部消す → すぐ復活し、カウントは続きから増える
2. `kubectl delete pod -n counter -l app=redis` で Redis を消す → 復活するが、カウントは 1 に戻る

2 でデータが消えたのは、コンテナのファイルシステムが Pod と一緒に捨てられるからです。Docker でボリュームを付けない場合と同じです。

## 手順5: 無停止で v2 に更新する

別のターミナルでアクセスを流し続けます。

```bash
while true; do curl -s localhost:30080 || echo "ERROR"; sleep 0.5; done
```

`app.py` の返す文言を少し変えてから、v2 をビルドして切り替えます。

```bash
docker build -t counter:v2 .
kind load docker-image counter:v2 --name intro
kubectl set image -n counter deployment/counter counter=counter:v2
kubectl rollout status -n counter deployment/counter
```

!!! success "確認ポイント"

    ループの出力が v1 と v2 の混在を経て v2 だけになり、その間 ERROR がほぼ出ないこと。readinessProbe が通った Pod にだけトラフィックが流れるおかげです。

## チャレンジ

- [ ] ConfigMap の `GREETING` を `こんにちは` に変え、画面に反映させる（ヒント: 環境変数は再起動が必要）
- [ ] Redis に PersistentVolumeClaim を付け、手順4-2 でもカウントが残るようにする（kind には既定の StorageClass `standard` があります）
- [ ] `REDIS_HOST` をわざと存在しない名前にして、`kubectl logs` と `kubectl describe` から原因を突き止める
- [ ] 片付け: `kubectl delete namespace counter` で中身ごと消えることを確認し、最後に `kind delete cluster --name intro`
