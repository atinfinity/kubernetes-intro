# ConfigMap と Secret: 設定をイメージの外に出す

同じイメージを開発・本番で使い回すために、設定はイメージの外に置きます。Compose の `environment:` や `env_file:`、設定ファイルのバインドマウントに当たるのがこの2つです。

- **ConfigMap:** 普通の設定値や設定ファイル
- **Secret:** パスワードや API キー。ただし中身は base64 で、暗号化ではありません。本番では RBAC で閲覧を絞り、etcd の暗号化や外部のシークレット管理と組み合わせます

使い方は「環境変数として渡す」か「ファイルとしてマウントする」の2通りです。

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
data:
  APP_MODE: staging
  index.html: |
    <h1>Hello from ConfigMap!</h1>
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          env:
            - name: APP_MODE            # 環境変数として渡す
              valueFrom:
                configMapKeyRef:
                  name: web-config
                  key: APP_MODE
            - name: API_KEY             # Secret から渡す
              valueFrom:
                secretKeyRef:
                  name: web-secret
                  key: api-key
          volumeMounts:
            - name: html                # ファイルとしてマウント
              mountPath: /usr/share/nginx/html
      volumes:
        - name: html
          configMap:
            name: web-config
            items:
              - key: index.html
                path: index.html
```

1つのファイルに `---` 区切りで複数のリソースを書けます。

## 演習4: 設定を差し替える

1. Secret をコマンドで作る: `kubectl create secret generic web-secret --from-literal=api-key=s3cr3t`
2. 上の YAML を `config.yaml` として保存し、`kubectl apply -f config.yaml`（演習2 の Deployment `web` が上書きされます）
3. http://localhost:30080 を開き、「Hello from ConfigMap!」が出ることを確認する
4. `kubectl exec deploy/web -- env | grep -E 'APP_MODE|API_KEY'` で環境変数を確認する
5. `kubectl get secret web-secret -o yaml` で中身を見て、`echo czNjcjN0 | base64 -d` で復号できてしまうことを確かめる
6. ConfigMap の `APP_MODE` を `production` に、`index.html` の文言も変えて apply する

!!! success "確認ポイント"

    手順6 の後、マウントした `index.html` は数十秒〜1分ほどで自動的に切り替わります。一方、環境変数の `APP_MODE` は古いままです。環境変数はコンテナ起動時にしか読まれないためで、`kubectl rollout restart deployment/web` で Pod を入れ替えると反映されます。

!!! tip "チャレンジ"

    `envFrom` を使うと ConfigMap の全キーを一括で環境変数にできます。`kubectl explain deployment.spec.template.spec.containers.envFrom` で書き方を調べて試してください。
