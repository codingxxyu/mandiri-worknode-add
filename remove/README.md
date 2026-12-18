# 移出：把鲲鹏 worker04 从 arm-workloadcluster 中移出

命令都在 global-master01（10.243.166.6，登录 `root` / `<密码另行提供>`）上执行，先 `cd /root/baremetal-node-add`。命令里要填的空：`<WL kubeconfig>`（Workload Cluster 的 kubeconfig 路径）、`<Machine 名>`（第 2 步查到）。

## 1. 排空节点

```bash
kubectl --kubeconfig <WL kubeconfig> drain arm-workloadcluster-worker04 --ignore-daemonsets --delete-emptydir-data
```

## 2. 打删除标记，再缩容 4 → 3

```bash
kubectl -n cpaas-system get machines.cluster.x-k8s.io | grep worker04      # 第一列就是 <Machine 名>
kubectl -n cpaas-system annotate machines.cluster.x-k8s.io <Machine 名> cluster.x-k8s.io/delete-machine=true
kubectl -n cpaas-system scale machinedeployments.cluster.x-k8s.io arm-workloadcluster-worker-deployment --replicas=3
kubectl -n cpaas-system wait machines.cluster.x-k8s.io/<Machine 名> --for=delete --timeout=30m
```

顺序不能反：不打标记直接缩容，CAPI 会任选一台删除，可能删掉现有的虚拟机 Worker。

## 3. 从 Worker Pool 移除

编辑 `02-worker-pool.yaml`，删掉 `hostname: arm-workloadcluster-worker04` 那一条（`name`、`hostname`、`networkDevice` 三行）。

```bash
kubectl diff -f 02-worker-pool.yaml        # 应只少了这 3 行
kubectl apply -f 02-worker-pool.yaml
kubectl -n cpaas-system get machineinventorypools.infrastructure.cluster.x-k8s.io arm-workloadcluster-worker-pool
```

要求：`TOTAL=3`、`AVAILABLE=0`。

## 4. 主机处理

- **以后还要加回来**：保留 Inventory，下次从 [add/README.md](../add/README.md) 第 3 步开始，不用再装 ISO。
- **交还客户**：先在 iBMC 中关机、擦盘，再与研发确认后删除 Inventory 对象。移出操作本身不擦盘、不重置 OS。

## 5. 记录

- `05-worker-machine-deployment.yaml`：`replicas` 改回 `3`，只改文件做记录，不 apply；
- 集群仓库 README 拓扑表：删去 worker04。
