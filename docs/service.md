# Service: 変わり続ける Pod に固定の入口を作る

Pod は作り直されるたびに IP が変わるので、IP を直接使うとすぐ壊れます。**Service** はラベルで選んだ Pod 群に固定の IP と DNS 名を与え、リクエストをその中のどれかに振り分けます。Compose でサービス名をホスト名として使えるのと同じ感覚です。

<figure markdown="span">
  ![Service はラベルが一致する Pod にだけリクエストを振り分ける](images/service.png)
  <figcaption>Service の振り分け · selector とラベルの一致</figcaption>
</figure>

| type | 届く範囲 | 主な用途 |
| --- | --- | --- |
| ClusterIP（既定） | クラスタ内部のみ | アプリ→DB など、内部通信 |
| NodePort | 各ノードのポート（30000〜32767） | 検証環境での簡易公開 |
| LoadBalancer | クラウドのロードバランサー経由 | クラウド上での本番公開 |

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web          # このラベルの Pod に振り分ける
  ports:
    - port: 80        # Service 自体のポート
      targetPort: 80  # Pod 側のポート
```

クラスタ内からは `http://web`（同じ Namespace）や `http://web.default.svc.cluster.local`（完全な名前）で届きます。

## 演習3: Service でつなぐ

演習2 の Deployment `web` が動いている前提です。

1. 上の YAML を `svc.yaml` として保存し、`kubectl apply -f svc.yaml`
2. `kubectl get svc web` で CLUSTER-IP を確認する
3. `kubectl get endpointslices -l kubernetes.io/service-name=web` で、振り分け先に Pod の IP が並んでいることを確認する
4. 使い捨ての Pod からアクセスする: `kubectl run tmp --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://web`
5. YAML に `type: NodePort` と `nodePort: 30080` を足して apply し直し、ホストのブラウザで http://localhost:30080 を開く（演習0 の `extraPortMappings` がここで効きます）

手順5 の `spec` は次のようになります。

```yaml
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

!!! success "確認ポイント"

    `kubectl delete pod` で Pod を壊しても、Service の IP と名前は変わらず、アクセスし続けられます。振り分け先のリストだけが自動で更新されます。

!!! tip "チャレンジ"

    `kubectl scale deployment web --replicas=0` にしたとき、手順3・4 の結果はどう変わるでしょうか。確かめたら `--replicas=3` に戻しておきます。
