# 移出：把鲲鹏 worker04 从 arm-workloadcluster 中移出

节点规划见[根目录 README](../README.md)。命令都在管理节点、本仓库根目录执行。

## 0. 填值

```bash
export WL=          # Workload Cluster 的 kubeconfig 路径
export KP_INV=      # 鲲鹏的 Inventory 名（加入时填的那个）
export MACHINE=     # 当前绑定鲲鹏的 Machine 名，即该 Inventory 的 baremetal.alauda.io/owner-machine 注解
export KP_IDX=3     # 鲲鹏在 Pool 列表里的位置，从 0 数；按加入顺序是 3

export NS=cpaas-system POOL=arm-workloadcluster-worker-pool \
       MD=arm-workloadcluster-worker-deployment KP_HOST=arm-workloadcluster-worker04
```

`MACHINE` 在滚动升级后会变，要填当前的值，而且要在第 2 步缩容之前填：缩容后这个注解会被清除。

## 1. 排空节点

```bash
kubectl --kubeconfig $WL drain $KP_HOST --ignore-daemonsets --delete-emptydir-data
```

## 2. 打删除标记，再缩容 4 → 3

```bash
kubectl -n $NS patch machines.cluster.x-k8s.io $MACHINE --type=merge \
  --patch-file remove/01-machine-delete-annotation.patch.yaml
kubectl -n $NS patch machinedeployment $MD --type=merge \
  --patch-file remove/02-worker-md-replicas-3.patch.yaml
kubectl -n $NS wait machines.cluster.x-k8s.io/$MACHINE --for=delete --timeout=30m
```

顺序不能反：不打标记直接缩容，CAPI 会任选一台删除，可能删掉 DCS 虚拟机。

## 3. 从 Worker Pool 移除

```bash
sed -e "s/<KP_INV>/$KP_INV/g" -e "s/<KP_IDX>/$KP_IDX/g" \
  remove/03-worker-pool-remove-kunpeng.patch.yaml > /tmp/kp-remove-pool.yaml
kubectl -n $NS patch machineinventorypool $POOL --type=json --patch-file /tmp/kp-remove-pool.yaml
```

patch 会先核对 `KP_IDX` 位置上是不是 `KP_INV`，对不上就报错、什么都不改；这时把 `KP_IDX` 改对再执行。

## 4. 主机处理

- **以后还要加回来**：保留 Inventory，下次从 [add/README.md](../add/README.md) 第 4 步开始，不用再装 ISO。
- **交还客户**：先在 iBMC 中关机、擦盘，再与研发确认后删除 Inventory 对象。移出操作本身不擦盘、不重置 OS。

## 5. 同步集群仓库

- `worker/02-worker-pool.yaml`：删除鲲鹏这一条；
- `worker/05-worker-machine-deployment.yaml`：改回 `replicas: 3`；
- 集群仓库 README 拓扑表：删去 worker04。
