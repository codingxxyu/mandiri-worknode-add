# 加入：鲲鹏 worker04 加入 arm-workloadcluster

Worker ISO 已经准备好。管理节点上的命令都在 global-master01（10.243.166.6，登录 `root` / `<密码另行提供>`）上执行，先 `cd /root/baremetal-node-add`。前提（防火墙放通、硬件准备）见[根目录 README](../README.md)。

命令里要填的空：

| 空 | 填什么 | 什么时候知道 |
|---|---|---|
| `<系统盘 ID>` | 鲲鹏系统盘在 `/dev/disk/by-id/` 下的名字 | 第 2 步 |
| `<鲲鹏 Inventory 名>` | 鲲鹏注册后新出现的 Inventory | 第 3 步 |
| `<网卡名>` | 鲲鹏业务网卡名（现有 3 台是 `enp4s0`，物理机一般不同） | 第 1 步 |
| `<WL kubeconfig>` | Workload Cluster 的 kubeconfig 路径 | 第 5 步 |

## 1. 从 ISO 启动并配 IP（iBMC、鲲鹏上）

在 iBMC 虚拟介质中挂载 ISO，设光驱优先启动。进入 Live OS 后：

```bash
nmcli connection modify "Wired connection 1" ipv4.method manual \
  ipv4.addresses 10.243.166.153/28 ipv4.gateway 10.243.166.145 \
  ipv4.dns 8.8.8.8 ipv4.ignore-auto-dns yes
nmcli connection up "Wired connection 1"
```

## 2. 指定系统盘，等安装完成（鲲鹏上）

```bash
sudo ln -sf /dev/disk/by-id/<系统盘 ID> /dev/elemental-install-target
```

主机会自动注册、装系统、弹出 ISO 并重启（ISO 没弹出就在 iBMC 手动卸载，改硬盘启动）。

## 3. 加入 Worker Pool

找到鲲鹏的 Inventory：按创建时间排序，最后新出现、又不在 Pool 里的那一条就是鲲鹏。

```bash
kubectl -n cpaas-system get machineinventories.elemental.cattle.io --sort-by=.metadata.creationTimestamp
```

编辑 `02-worker-pool.yaml`，在 `machineInventories` 末尾追加一条（缩进和上面 3 条对齐）：

```yaml
    - name: "<鲲鹏 Inventory 名>"
      hostname: arm-workloadcluster-worker04
      networkDevice: "<网卡名>"
```

```bash
kubectl diff -f 02-worker-pool.yaml        # 应只多出这 3 行
kubectl apply -f 02-worker-pool.yaml
kubectl -n cpaas-system get machineinventorypools.infrastructure.cluster.x-k8s.io arm-workloadcluster-worker-pool
```

要求：`TOTAL=4`、`AVAILABLE=1`。

## 4. 副本数 3 → 4

```bash
kubectl -n cpaas-system scale machinedeployments.cluster.x-k8s.io arm-workloadcluster-worker-deployment --replicas=4
kubectl -n cpaas-system get baremetalmachine -w      # 等新的那台到 Running
```

新机器会经过 `Pending → Allocated → Reprovisioning → Running`。Reprovisioning 会重写一次 OS，物理机重启自检较慢，要等一段时间。

副本数用 `scale` 改，不要 `apply` 整个 MachineDeployment 文件：文件和集群里的模板引用不一致时，`apply` 会触发全部 Worker 滚动重装。

## 5. 验收

```bash
kubectl --kubeconfig <WL kubeconfig> get node arm-workloadcluster-worker04 -o wide
```

要求：`Ready`，IP `10.243.166.153`，架构 `arm64`。

## 6. 记录

- `05-worker-machine-deployment.yaml`：把 `replicas` 改成 `4`，只改文件做记录，不 apply；
- `02-worker-pool.yaml` 第 3 步已经改好；
- 集群仓库 README 拓扑表：增加 `Worker 4 | arm-workloadcluster-worker04 | 10.243.166.153`。

## 出问题时

**第 2 步迟迟不注册或装不上**：先在鲲鹏上测网络，任一不通就找网络组：

```bash
curl -k -m5 https://10.243.166.5:11443/v2/          # 200 或 401 都算通
curl -k -m5 https://10.243.166.138:6443/healthz
curl -k -m5 -o /dev/null -w '%{http_code}\n' https://<Global 平台地址>/
```

**Live OS 里看不到业务网卡或 RAID 卷**（`nmcli device status`、`lsblk -d`）：ISO 缺这块硬件的驱动，找研发要带驱动的镜像。

**Inventory 停在 `AwaitingTarget`**：说明 Provider 用的是 4.5 的选盘方式，软链接无效，改用注解：

```bash
kubectl -n cpaas-system annotate machineinventories.elemental.cattle.io <鲲鹏 Inventory 名> \
  baremetal.alauda.io/install-target-device=<系统盘 ID>
```

**BaremetalMachine 变成 `Failed`**：记下原因，再按 [remove/README.md](../remove/README.md) 回到 3 副本并移出 Pool。

```bash
kubectl -n cpaas-system get baremetalmachine <NAME> -o jsonpath='{.status.conditions}{"\n"}'
journalctl -u elemental-system-agent --no-pager | tail -200     # 鲲鹏上
```
