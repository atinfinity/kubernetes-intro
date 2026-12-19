# アーキテクチャ概観

クラスタは、全体を管理する **コントロールプレーン** と、コンテナが実際に動く **ワーカーノード** でできています。私たちが直接触るのは `kubectl` だけで、その先はすべて API server 経由で動きます。

<figure markdown="span">
  ![操作はすべて API server を通り、各ノードの kubelet がコンテナを動かす](images/architecture.png)
  <figcaption>Kubernetesクラスタの構成 · コントロールプレーン + ワーカーノード2台</figcaption>
</figure>

`kubectl apply -f deploy.yaml` を実行したときの流れは次のとおりです。

1. kubectl が YAML を API server に送る
2. API server が「望む状態」を etcd に保存する
3. controller-manager が差分に気づき、必要な数の Pod を作る
4. scheduler が各 Pod を置くノードを決める
5. そのノードの kubelet がコンテナランタイムにコンテナを起動させる

各コンポーネントは互いに命令し合うのではなく、API server を「監視（watch）」して自分の仕事をします。だからどこかが一時的に止まっても、復帰すれば自然に追いつきます。

Docker でビルドしたイメージは OCI という標準形式なので、ランタイムが containerd でもそのまま動きます。
