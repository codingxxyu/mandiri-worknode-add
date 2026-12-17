# 移出：把鲲鹏 worker04 从 arm-workloadcluster 中移出

背景和节点规划见[根目录 README](../README.md)。

所有 `kubectl` 命令都在**本仓库根目录**、已连接 Global 的管理节点上执行，并在同一个 shell 里跑完：变量只在当前 shell 有效，换了终端先重跑第 0 步。

## 0. 变量

第 0 步必须在缩容（第 3 步）之前跑：缩容后 `owner-machine` 注解会被清除，就查不到 `MACHINE` 了。

```bash
export WL=<Workload Cluster 的 kubeconfig 路径>
export NS=cpaas-system
export POOL=arm-workloadcluster-worker-pool
export MD=arm-workloadcluster-worker-deployment
export KP_HOST=arm-workloadcluster-worker04

# 鲲鹏的 MachineInventory：按 hostname 从 Pool 里查
export KP_INV=$(kubectl -n $NS get machineinventorypool $POOL \
  -o jsonpath="{.spec.machineInventories[?(@.hostname==\"$KP_HOST\")].name}")

# 鲲鹏在 Pool 列表中的下标（从 0 数），第 5 步用
KP_IDX=$(kubectl -n $NS get machineinventorypool $POOL \
  -o jsonpath='{range .spec.machineInventories[*]}{.name}{"\n"}{end}' | grep -nx "$KP_INV" | cut -d: -f1)
export KP_IDX=$((KP_IDX - 1))

# 绑定鲲鹏的 Machine：滚动升级后名字会变，以 Inventory 的 owner-machine 注解为准
export MACHINE=$(kubectl -n $NS get machineinventories.elemental.cattle.io $KP_INV \
  -o jsonpath='{.metadata.annotations.baremetal\.alauda\.io/owner-machine}')

echo "KP_INV=$KP_INV KP_IDX=$KP_IDX MACHINE=$MACHINE"
```

要求：三个值都不为空，`KP_IDX` ≥ 0（按加入时的顺序应为 3）。`KP_INV` 为空说明 Pool 里 hostname 不是 `$KP_HOST`，用下面的命令看清楚后手工 `export`：

```bash
kubectl -n $NS get machineinventorypool $POOL \
  -o jsonpath='{range .spec.machineInventories[*]}{.name}{"\t"}{.hostname}{"\n"}{end}'
```

## 1. 移出前检查

```bash
kubectl -n $NS get machines.cluster.x-k8s.io $MACHINE \
  -o custom-columns='NAME:.metadata.name,NODE:.status.nodeRef.name,PHASE:.status.phase'
kubectl --kubeconfig $WL get nodes
```

要求：Machine 的 `NODE` 是 `arm-workloadcluster-worker04`，`PHASE=Running`；其余 3 台 Worker `Ready`，能接住鲲鹏上的业务。

## 2. 先手工排空（建议）

```bash
kubectl --kubeconfig $WL cordon $KP_HOST
kubectl --kubeconfig $WL drain $KP_HOST --ignore-daemonsets --delete-emptydir-data
```

CAPI 的 `nodeDrainTimeout` 为 5 分钟，超时会强制删除。先手工排空，可以提前发现被 PDB 卡住或使用本地存储的业务。

## 3. 打删除标记，再缩容 4 → 3

```bash
: "${MACHINE:?MACHINE 未设置，先跑第 0 步}"
kubectl -n $NS patch machines.cluster.x-k8s.io $MACHINE --type=merge \
  --patch-file remove/01-machine-delete-annotation.patch.yaml
kubectl -n $NS get machines.cluster.x-k8s.io $MACHINE \
  -o jsonpath='{.metadata.annotations.cluster\.x-k8s\.io/delete-machine}{"\n"}'   # 应输出 true

kubectl -n $NS patch machinedeployment $MD --type=merge \
  --patch-file remove/02-worker-md-replicas-3.patch.yaml
kubectl -n $NS wait machines.cluster.x-k8s.io/$MACHINE --for=delete --timeout=30m
```

必须先打标记再缩容，且只减 1。不打标记直接缩容，CAPI 会按自身顺序任选一台删除，可能删掉 DCS 虚拟机。

## 4. 确认释放

```bash
kubectl -n $NS get machines.cluster.x-k8s.io,baremetalmachine
kubectl -n $NS get machineinventories.elemental.cattle.io $KP_INV -o yaml | grep 'baremetal.alauda.io/'
kubectl --kubeconfig $WL get nodes
```

要求：`allocation-state: Available`，`owner-*` 注解已清除，`pool` 注解仍在；Workload Cluster 中不再有 `worker04`；其余 3 台 Worker `Ready`。

## 5. 从 Pool 中移除

不移除的话，以后扩容或滚动升级可能再次用到这台机器。patch 文件里的 `<KP_INV>`、`<KP_IDX>` 不要手改，用变量渲染出一份临时文件再 patch。文件里的 `test` 会先核对该下标上是不是鲲鹏，不一致时整个 patch 失败、什么都不改。

```bash
: "${KP_INV:?KP_INV 未设置}" "${KP_IDX:?KP_IDX 未设置}"
sed -e "s/<KP_INV>/$KP_INV/g" -e "s/<KP_IDX>/$KP_IDX/g" \
  remove/03-worker-pool-remove-kunpeng.patch.yaml > /tmp/kp-remove-pool.yaml
grep -v '^#' /tmp/kp-remove-pool.yaml   # 看一眼替换结果

# 先 dry-run，输出 patch 之后的完整列表，应该只剩原来 3 台
kubectl -n $NS patch machineinventorypool $POOL --type=json \
  --patch-file /tmp/kp-remove-pool.yaml --dry-run=server \
  -o jsonpath='{range .spec.machineInventories[*]}{.name}{"\t"}{.hostname}{"\n"}{end}'

kubectl -n $NS patch machineinventorypool $POOL --type=json \
  --patch-file /tmp/kp-remove-pool.yaml

kubectl -n $NS get machineinventorypool $POOL \
  -o custom-columns='READY:.status.conditions[?(@.type=="Ready")].status,TOTAL:.status.total,AVAILABLE:.status.available'
```

要求：`READY=True`、`TOTAL=3`、`AVAILABLE=0`。

## 6. 主机处理

- **以后还会加回来**：保留 MachineInventory。主机注册一次长期有效，下次按 [add/README.md](../add/README.md) 从第 6 步开始，不用再装 ISO（先在第 0 步之外手工 `export KP_INV`、`KP_NIC`）。
- **交还客户**：`clean` 只停 kubelet、清容器，**不擦盘、不重置 OS**，交还前在 iBMC 中擦除磁盘。删除 `MachineInventory` 对象的方法及是否触发 reset，4.5 文档也未写明，删除前先与研发确认；稳妥顺序是先关机擦盘，再删对象。

## 7. 同步集群仓库

- `worker/02-worker-pool.yaml`：删除鲲鹏这一条；
- `worker/05-worker-machine-deployment.yaml`：改回 `replicas: 3`；
- 集群仓库 README 拓扑表：删去 worker04。
