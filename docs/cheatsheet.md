# 逆引き kubectl コマンド集

「〇〇したい」から引けるようにまとめました。どのコマンドも `-n <Namespace>` で対象を切り替えられます。`<deploy>` などは名前に置き換えてください。

## 見る・探す

| やりたいこと | コマンド |
| --- | --- |
| 今どのクラスタを操作しているか知りたい | `kubectl config current-context` |
| 接続先クラスタを切り替えたい | `kubectl config use-context <名前>` |
| Pod の一覧を見たい | `kubectl get pods` |
| Pod がどのノードにいて IP は何か知りたい | `kubectl get pods -o wide` |
| 全 Namespace の Pod を見たい | `kubectl get pods -A` |
| 主なリソースをまとめて見たい | `kubectl get all` |
| 変化をリアルタイムで見張りたい | `kubectl get pods -w` |
| ラベルで絞り込みたい | `kubectl get pods -l app=web` |
| リソースの詳細と Events を見たい | `kubectl describe pod <pod>` |
| 現在の設定を YAML で見たい | `kubectl get deploy <deploy> -o yaml` |
| 特定の項目だけ取り出したい | `kubectl get pod <pod> -o jsonpath='{.status.podIP}'` |
| クラスタ内の出来事を時系列で見たい | `kubectl get events --sort-by=.lastTimestamp` |
| YAML のフィールドの意味を調べたい | `kubectl explain deployment.spec.strategy` |
| 使えるリソースの種類と略称を知りたい | `kubectl api-resources` |

## 作る・変える

| やりたいこと | コマンド |
| --- | --- |
| YAML を反映したい（作成も更新も） | `kubectl apply -f <ファイルまたはフォルダ>` |
| 反映前に差分を確認したい | `kubectl diff -f <ファイル>` |
| YAML の雛形を作りたい | `kubectl create deployment web --image=nginx:1.27 --dry-run=client -o yaml > deploy.yaml` |
| Service の雛形を作りたい | `kubectl expose deployment web --port=80 --dry-run=client -o yaml` |
| Pod の数を変えたい | `kubectl scale deployment <deploy> --replicas=5` |
| イメージを差し替えたい | `kubectl set image deployment/<deploy> <コンテナ名>=<イメージ>` |
| その場で設定を直接編集したい | `kubectl edit deployment <deploy>` |
| ラベルを付けたい | `kubectl label pod <pod> tier=frontend` |
| Secret を作りたい | `kubectl create secret generic <名前> --from-literal=key=value` |
| ファイルから ConfigMap を作りたい | `kubectl create configmap <名前> --from-file=nginx.conf` |

## デバッグする

| やりたいこと | コマンド |
| --- | --- |
| ログを見たい | `kubectl logs <pod>` |
| ログを流し続けたい | `kubectl logs -f <pod>` |
| クラッシュした直前のログを見たい | `kubectl logs <pod> --previous` |
| Deployment 配下の Pod のログを見たい | `kubectl logs deploy/<deploy>` |
| ラベルで複数 Pod のログをまとめて見たい | `kubectl logs -l app=web --prefix` |
| コンテナに入りたい | `kubectl exec -it <pod> -- sh` |
| コマンドを1回だけ実行したい | `kubectl exec <pod> -- env` |
| 手元から Pod / Service にアクセスしたい | `kubectl port-forward svc/<svc> 8080:80` |
| クラスタ内から疎通確認したい | `kubectl run tmp --rm -it --image=busybox:1.36 --restart=Never -- sh` |
| シェルのないイメージを調べたい | `kubectl debug -it <pod> --image=busybox:1.36 --target=<コンテナ名>` |
| Service の振り分け先を確かめたい | `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` |
| CPU / メモリ使用量を見たい | `kubectl top pods`（metrics-server が必要） |
| Pod と手元でファイルをやり取りしたい | `kubectl cp <pod>:/path/file ./file` |

## ロールアウトを管理する

| やりたいこと | コマンド |
| --- | --- |
| 更新の完了を待ちたい | `kubectl rollout status deployment/<deploy>` |
| 更新履歴を見たい | `kubectl rollout history deployment/<deploy>` |
| 直前のバージョンに戻したい | `kubectl rollout undo deployment/<deploy>` |
| 特定の版に戻したい | `kubectl rollout undo deployment/<deploy> --to-revision=2` |
| 設定はそのままで Pod を入れ替えたい | `kubectl rollout restart deployment/<deploy>` |

## 消す・片付ける

| やりたいこと | コマンド |
| --- | --- |
| YAML で作ったものをまとめて消したい | `kubectl delete -f <ファイルまたはフォルダ>` |
| ラベルでまとめて消したい | `kubectl delete pod -l app=web` |
| Namespace ごと全部消したい | `kubectl delete namespace <ns>` |
| ノードをメンテナンスのため空けたい | `kubectl drain <node> --ignore-daemonsets` |
| メンテナンス後にノードを戻したい | `kubectl uncordon <node>` |
| kind のクラスタを消したい | `kind delete cluster --name <名前>` |

打鍵を減らすなら、`alias k=kubectl` とシェル補完（`source <(kubectl completion bash)`、zsh なら `zsh`）を設定しておくと便利です。リソース名は `po`（pods）、`deploy`、`svc`、`cm`（configmaps）、`ns` など略称でも打てます。
