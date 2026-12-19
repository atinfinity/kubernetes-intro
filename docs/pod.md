# Pod: デプロイの最小単位

Kubernetes はコンテナを直接扱わず、**Pod** という入れ物に入れて扱います。Pod は1個以上のコンテナのグループで、中のコンテナは IP アドレスとボリュームを共有します（同じ Pod 内なら `localhost` で通信できます）。ほとんどの場合は「1 Pod = 1 コンテナ」です。

`docker run` と Pod の YAML を並べると、対応が分かります。

```bash
docker run -d --name web -p 8080:80 -e GREETING=hello nginx:1.27
```

```yaml
apiVersion: v1          # API のバージョン
kind: Pod               # リソースの種類
metadata:
  name: web             # --name web
  labels:
    app: web            # 後で「検索」に使うタグ
spec:
  containers:
    - name: nginx
      image: nginx:1.27  # イメージ
      ports:
        - containerPort: 80
      env:
        - name: GREETING  # -e GREETING=hello
          value: hello
```

どのリソースも `apiVersion` / `kind` / `metadata` / `spec` の4つで書きます。`-p 8080:80` に当たるものが Pod にないのは、外部公開を Service という別のリソースが担うからです。

## 演習1: Pod を動かして観察する

1. 上の YAML を `pod.yaml` として保存し、`kubectl apply -f pod.yaml` で作成する
2. `kubectl get pods -o wide` で状態、Pod の IP、動いているノードを確認する
3. `kubectl describe pod web` の末尾にある Events を読む（Scheduled → Pulling → Started の流れが見えます）
4. `kubectl logs web` でログを見る（`docker logs` 相当）
5. `kubectl exec -it web -- sh` で中に入り、`echo $GREETING` を実行する（`docker exec` 相当）
6. `kubectl port-forward pod/web 8080:80` を実行し、ブラウザで http://localhost:8080 を開く
7. `kubectl delete pod web` で削除し、`kubectl get pods` で消えたことを確認する

!!! success "確認ポイント"

    手順7で削除した Pod は、二度と復活しません。単体の Pod には「数を守る」仕組みがないからです。この弱点を補うのが次の Deployment です。

!!! tip "チャレンジ"

    `image: nginx:9.99`（存在しないタグ）に変えて apply し、`kubectl get pods` と `kubectl describe` で `ErrImagePull` / `ImagePullBackOff` がどう見えるか確かめてください。
