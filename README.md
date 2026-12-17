# 鲲鹏 ARM 物理机作为 Worker 加入 / 移出 arm-workloadcluster

本文是在 `arm-workloadcluster`（ACP 4.4.1，Bare Metal Provider，`alaudaos.k.25`）已经运行的前提下，把一台客户提供的鲲鹏 ARM64 物理机作为第 4 台 Worker 加入集群，以及之后把它移出集群的执行单。

集群的部署清单和完整安装流程在 [baremetal-workloadcluster-arm](https://github.com/codingxxyu/baremetal-workloadcluster-arm) 仓库（下称“集群仓库”），本文引用的 `worker/...` 文件和 README 章节都在那里。

依据：ACP 文档《Manage Nodes on Bare Metal》《Register Hosts》《Communication Matrix》（docs.alauda.io/container_platform/4.5，2026-12-04 取得）。离线文档只有 4.5，选系统盘的方式在 4.4.1 与 4.5 之间不同，本文沿用集群仓库 README 的 4.4.1 做法（软链接），并注明 4.5 的做法。

所有 `kubectl` 命令默认在本仓库根目录、已连接 Global 的管理节点上执行；`<WL>` 是 Workload Cluster 的 kubeconfig。

## 文件清单

| 文件 | 用途 | 对应步骤 | 执行方式 |
|---|---|---|---|
| `add/00-worker-registration.yaml` | 现有 Worker MachineRegistration，仅作参考 | 2.1 | 只在 Registration 不存在时 `apply` |
| `add/01-worker-seedimage.yaml` | Worker SeedImage，生成 ARM64 ISO | 2.1 | `apply`（过期时先删 SeedImage 再 `apply`） |
| `add/02-worker-pool-add-kunpeng.patch.yaml` | 把鲲鹏追加到 Worker Pool | 2.5 | `patch --type=json` |
| `add/03-worker-md-replicas-4.patch.yaml` | 副本数 3 → 4 | 2.6 | `patch --type=merge` |
| `remove/01-machine-delete-annotation.patch.yaml` | 给鲲鹏的 Machine 打删除标记 | 3.3 | `patch --type=merge` |
| `remove/02-worker-md-replicas-3.patch.yaml` | 副本数 4 → 3 | 3.3 | `patch --type=merge` |
| `remove/03-worker-pool-remove-kunpeng.patch.yaml` | 把鲲鹏从 Worker Pool 移除 | 3.5 | `patch --type=json` |

Pool 用 patch 而不是 apply 整个对象，避免覆盖现有 3 台 Worker 的条目。每个文件开头都写了执行命令和前置条件。

`<KP_INV>`、`<KP_NIC>` 要在装完系统（2.4）后替换。执行 `add/02`、`remove/03` 之前检查没有遗留占位符：

```bash
grep -n '<KP_' add/*.yaml remove/*.yaml
```

## 0. 本次节点规划

| 项目 | 值 |
|---|---|
| 主机名 | `arm-workloadcluster-worker04` |
| 节点 IP | `10.243.166.153/28` |
| 网段 | `10.243.166.144/28`（可用 .146–.158） |
| 网关 | `10.243.166.145` |
| DNS | `8.8.8.8`（待确认，见 1.3） |
| Live ISO 连接名 | `Wired connection 1`（先确认它绑定的网卡，见 2.2） |
| 所属节点组 | 现有 Worker 组：`arm-workloadcluster-worker-pool` / `arm-workloadcluster-worker-deployment` |
| MachineDeployment 副本数 | 加入后 3 → 4，移出后 4 → 3 |

不需要：新建 MachineRegistration、手工创建 MachineInventory、新建 Pool、修改 `elemental-image-catalog`（同为 arm64 / K25 / `v1.35.6-acp.9`）。

## 1. 加入前检查

### 1.1 集群状态

```bash
kubectl -n cpaas-system get cluster,kcp,machinedeployment,machine,baremetalmachine

kubectl -n cpaas-system get machineinventorypool arm-workloadcluster-worker-pool \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOTAL:.status.total,AVAILABLE:.status.available'

kubectl -n cpaas-system get cm elemental-image-catalog \
  -o jsonpath='{.data.v1\.35\.6-acp\.9_arm64_alaudaos\.k\.25}{"\n"}'
```

要求：所有 Machine / BaremetalMachine 为 `Running`；Worker Pool `READY=True`、`TOTAL=3`、`AVAILABLE=0`；catalog key 输出 `10.243.166.5:11443/tkestack/kubeos-rootfs:baremetal`。

### 1.2 网段与防火墙

鲲鹏在 `10.243.166.144/28`，与现有节点（.130–.135、VIP .138）和 Registry（.5）不在同一网段，流量经网关 `.145` 路由。Worker 不需要与 VIP 同一二层，但网段间必须放通：

| 方向 | 端口 | 用途 |
|---|---|---|
| 10.243.166.153 → Global 平台地址 | TCP 443 | 注册、拉取 plan |
| 10.243.166.153 → 10.243.166.5 | TCP 11443 | 装 OS 拉 rootfs、节点拉镜像 |
| 10.243.166.153 → 10.243.166.138 | TCP 6443 | kubeadm join、kubelet |
| 10.243.166.153 → 10.243.166.130–132 | TCP 6641、6642 | Kube-OVN ovsdb |
| 10.243.166.153 ↔ 10.243.166.130–135 | UDP 6081、TCP 10250 | Geneve 隧道、kubelet |
| 10.243.166.153 → NTP | UDP 123 | 时钟同步 |

最省事的申请方式：`.144/28` 与 `.128/28`（以现有节点实际网段为准）之间全部放通。只放通 443 时，主机能注册，但会在装系统或 join 时失败。

### 1.3 待确认

在任意一台现有 Worker 上执行：

```bash
ip -4 addr; ip route
cat /etc/resolv.conf
```

- **现有节点的掩码**：如果是 /28，与鲲鹏是两个网段，正常路由。如果是更大的掩码（例如 /24），现有节点会把 .153 当成同一二层直接回包，而鲲鹏经网关发出，来回路径不一致，经过有状态防火墙时会被丢包。这种情况先找网络组解决，再继续。
- **DNS**：如果现有节点不用 `8.8.8.8`，或内网访问不了 `8.8.8.8`，改用现有节点的 DNS。DNS 不通不影响装系统和 join（Registry、VIP 都是 IP），但 CoreDNS 调度到该节点时外部域名会解析超时；Global 平台地址如果是域名，注册阶段也需要能解析。

### 1.4 iBMC / 硬件

- UEFI 启动；能读到 SMBIOS（`dmidecode -s system-uuid` 有值，且与现有 6 台不重复）。
- 系统盘做好 RAID，建议 ≥ 100 GiB；旧 OS 盘先擦除，确保从 ISO 启动而不是旧系统。
- 在 BIOS/BMC 中把时钟设为 UTC，与现有节点误差 ≤ 10 秒。
- 业务网卡尽量用单网卡；如需 bond，先与研发确认 4.4.1 Provider 能否在 `observedNetwork` 中识别 bond。

## 2. 加入步骤

### 2.1 获取 Worker ISO

复用现有 Worker Registration，不新建：

```bash
kubectl -n cpaas-system get seedimage arm-workloadcluster-worker-registration-iso \
  -o custom-columns='REASON:.status.conditions[?(@.type=="SeedImageReady")].reason,URL:.status.downloadURL,SUM:.status.checksumURL'
```

`URL` 为空表示 240 分钟后已被清理。只删 SeedImage 重建，**不要删 MachineRegistration**：

```bash
kubectl -n cpaas-system get machineregistration arm-workloadcluster-worker-registration   # 应该存在
kubectl -n cpaas-system delete seedimage arm-workloadcluster-worker-registration-iso
kubectl apply --dry-run=server -f add/01-worker-seedimage.yaml
kubectl apply -f add/01-worker-seedimage.yaml
```

Registration 返回 NotFound 时，先 `kubectl apply -f add/00-worker-registration.yaml`，再 apply SeedImage。

等 `SeedImageReady=True` 且 `URL` 非空后下载，并用 checksum 校验。新 URL 4 小时后失效，拿到后尽快开始 2.2。

### 2.2 从 ISO 启动并配置网络

1. 在 iBMC 虚拟介质挂载 ISO，设置光驱优先启动，开机进入 ARM64 Live OS。
2. 确认 `Wired connection 1` 绑定的是规划的业务网卡（看 DEVICE 列）。物理机多网卡时编号 1 不一定是业务网卡，绑错就改对应编号的连接：

   ```bash
   nmcli connection show
   ```

3. 配置最终静态 IP（Provider 重装节点时沿用 `observedNetwork` 记录的地址，所以这里直接配最终 IP）：

   ```bash
   nmcli connection modify "Wired connection 1" ipv4.method manual \
     ipv4.addresses 10.243.166.153/28 ipv4.gateway 10.243.166.145 \
     ipv4.dns 8.8.8.8 ipv4.ignore-auto-dns yes
   nmcli connection up "Wired connection 1"
   ip -4 addr; ip route
   ```

4. 在等待注册前先测连通性，提前暴露防火墙问题：

   ```bash
   ping -c3 10.243.166.145
   curl -k -m5 https://10.243.166.5:11443/v2/          # 200 或 401 都表示可达
   curl -k -m5 https://10.243.166.138:6443/healthz
   curl -k -m5 -o /dev/null -w '%{http_code}\n' https://<GLOBAL_PLATFORM_ADDRESS>/
   ping -c3 10.243.166.133
   ```

   任一不通，先找网络组处理，不要继续。

### 2.3 选择系统盘并安装

按集群仓库 README 6.2.2–6.2.5 执行：

```bash
lsblk -d -e7 -o NAME,PATH,TYPE,SIZE,MODEL,SERIAL,WWN,HCTL
ls -l /dev/disk/by-id/
lsblk -o NAME,PATH,TYPE,SIZE,FSTYPE,LABEL,PARTLABEL,MOUNTPOINTS   # 检查有无 COS_* 残留

DISK_BY_ID=/dev/disk/by-id/<CONFIRMED_SYSTEM_DISK_ID>
test -b "$DISK_BY_ID"
sudo rm -f /dev/elemental-install-target
sudo ln -s "$DISK_BY_ID" /dev/elemental-install-target
readlink -f /dev/elemental-install-target
```

等注册和安装完成（`eject-cd: true`、`reboot: true` 会自动弹出 ISO 并重启）。没自动弹出就在 iBMC 手动卸载，改为硬盘优先启动。

> 如果 Inventory 停在 `status.install.phase=AwaitingTarget`，说明 Provider 已是 4.5 的选盘方式，软链接无效。改用注解选盘：
>
> ```bash
> kubectl -n cpaas-system get machineinventories.elemental.cattle.io <KP_INV> \
>   -o jsonpath='{range .status.install.candidates[*]}{.id}{"\t"}{.eligible}{"\t"}{.path}{"\t"}{.sizeBytes}{"\n"}{end}'
> kubectl -n cpaas-system annotate machineinventories.elemental.cattle.io <KP_INV> \
>   baremetal.alauda.io/install-target-device=<disk-id>
> ```

### 2.4 核对 Inventory

```bash
kubectl -n cpaas-system get machineinventories.elemental.cattle.io \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,PLAN:.status.plan.state,ARCH:.metadata.labels.os\.baremetal\.alauda\.io/arch,OS:.metadata.labels.os\.baremetal\.alauda\.io/id,POOL:.metadata.annotations.baremetal\.alauda\.io/pool,NIC:.spec.observedNetwork.interfaces[0].name'
```

新出现的 `arm-workloadcluster-worker-arm64-<UUID>` 即 `<KP_INV>`，要求：

- `READY=True`，`PLAN=Applied`；
- `ARCH=arm64`，`OS=alaudaos.k.25`；
- `POOL` 为空；
- `NIC` 是 2.2 中确认的业务网卡，记为 `<KP_NIC>`；
- 系统已从硬盘启动，IP 为 `10.243.166.153`。

### 2.5 追加到 Worker Pool

```bash
# 先把文件里的 <KP_INV>、<KP_NIC> 换成 2.4 查到的值
grep -n '<KP_' add/02-worker-pool-add-kunpeng.patch.yaml   # 应无输出

kubectl -n cpaas-system patch machineinventorypool arm-workloadcluster-worker-pool \
  --type=json --patch-file add/02-worker-pool-add-kunpeng.patch.yaml

kubectl -n cpaas-system get machineinventorypool arm-workloadcluster-worker-pool \
  -o custom-columns='READY:.status.conditions[?(@.type=="Ready")].status,TOTAL:.status.total,AVAILABLE:.status.available'
```

要求：`READY=True`、`TOTAL=4`、`AVAILABLE=1`。

### 2.6 副本数 3 → 4

```bash
kubectl -n cpaas-system patch machinedeployment arm-workloadcluster-worker-deployment \
  --type=merge --patch-file add/03-worker-md-replicas-4.patch.yaml
kubectl -n cpaas-system get baremetalmachine -w
```

新 BaremetalMachine 依次经过 `Pending → Allocated → Reprovisioning → Running`；Reprovisioning 会用 catalog 中的 rootfs 重写 OS。Pool 中只有这一台空闲，所以一定分配到鲲鹏。

### 2.7 验收

```bash
kubectl --kubeconfig <WL> get nodes -o wide
kubectl --kubeconfig <WL> get node arm-workloadcluster-worker04 \
  -o custom-columns='NAME:.metadata.name,ARCH:.status.nodeInfo.architecture,ROLE:.metadata.labels.kube-ovn/role'
kubectl --kubeconfig <WL> -n kube-system get pods -o wide | grep worker04
```

要求：`worker04` `Ready`、`arm64`、IP `10.243.166.153`、`kube-ovn/role=worker`；节点上的 kube-ovn-cni、ovs-ovn 等 Pod 正常。再调度一个测试 Pod 到该节点，验证 Pod↔Pod（跨网段节点）、Pod→Service、外部域名解析。

### 2.8 同步集群仓库

- `worker/02-worker-pool.yaml`：追加 `<KP_INV>` / `arm-workloadcluster-worker04` / `<KP_NIC>`；
- `worker/05-worker-machine-deployment.yaml`：`replicas: 4`；
- 集群仓库 README 拓扑表：增加 `Worker 4 | arm-workloadcluster-worker04 | 10.243.166.153`（网段 .144/28，网关 .145）。

### 2.9 加入失败的回退

BaremetalMachine 进入 `Failed` 时，先记录原因再处理：

```bash
kubectl -n cpaas-system get baremetalmachine <NAME> -o jsonpath='{.status.conditions}{"\n"}'
# 鲲鹏主机上
journalctl -u elemental-system-agent --no-pager | tail -200
```

常见原因：防火墙未放通 11443/6443（见 1.2）、`ImageCatalogMiss`、网卡名不对。记录后按第 3 节 3.3–3.5 回到 3 副本并把它移出 Pool。

## 3. 移出步骤（指定移出鲲鹏）

### 3.1 找到绑定鲲鹏的 Machine

```bash
kubectl -n cpaas-system get machineinventory <KP_INV> \
  -o jsonpath='{.metadata.annotations.baremetal\.alauda\.io/owner-machine}{"\n"}'
```

滚动升级后 Machine 名会变，以 Inventory 的 `owner-machine` 为准，记为 `<MACHINE>`。

### 3.2 先手工排空（建议）

```bash
kubectl --kubeconfig <WL> cordon arm-workloadcluster-worker04
kubectl --kubeconfig <WL> drain arm-workloadcluster-worker04 --ignore-daemonsets --delete-emptydir-data
```

CAPI 的 `nodeDrainTimeout` 为 5 分钟，超时会强制删除。先手工排空，可以提前发现被 PDB 卡住或使用本地存储的业务。

### 3.3 打删除标记，再缩容 4 → 3

```bash
kubectl -n cpaas-system patch machine <MACHINE> \
  --type=merge --patch-file remove/01-machine-delete-annotation.patch.yaml
kubectl -n cpaas-system get machine <MACHINE> -o jsonpath='{.metadata.annotations.cluster\.x-k8s\.io/delete-machine}{"\n"}'   # 应输出 true

kubectl -n cpaas-system patch machinedeployment arm-workloadcluster-worker-deployment \
  --type=merge --patch-file remove/02-worker-md-replicas-3.patch.yaml
```

必须先打标记再缩容，且只减 1。不打标记直接缩容，CAPI 会按自身顺序任选一台删除，可能删掉 DCS 虚拟机。

### 3.4 确认释放

```bash
kubectl -n cpaas-system get machine,baremetalmachine
kubectl -n cpaas-system get machineinventory <KP_INV> -o yaml | grep 'baremetal.alauda.io/'
kubectl --kubeconfig <WL> get nodes
```

要求：`allocation-state: Available`，`owner-*` 注解已清除，`pool` 注解仍在；Workload Cluster 中不再有 `worker04`；其余 3 台 Worker `Ready`。

### 3.5 从 Pool 中移除

不移除的话，以后扩容或滚动升级可能再次用到这台机器。

```bash
# 确认鲲鹏在第几条（从 0 数）；不是第 4 行（下标 3）就改文件里的两处 /3
kubectl -n cpaas-system get machineinventorypool arm-workloadcluster-worker-pool \
  -o jsonpath='{range .spec.machineInventories[*]}{.name}{"\n"}{end}'
grep -n '<KP_' remove/03-worker-pool-remove-kunpeng.patch.yaml   # 应无输出

kubectl -n cpaas-system patch machineinventorypool arm-workloadcluster-worker-pool \
  --type=json --patch-file remove/03-worker-pool-remove-kunpeng.patch.yaml
kubectl -n cpaas-system get machineinventorypool arm-workloadcluster-worker-pool \
  -o custom-columns='READY:.status.conditions[?(@.type=="Ready")].status,TOTAL:.status.total,AVAILABLE:.status.available'
```

要求：`READY=True`、`TOTAL=3`、`AVAILABLE=0`。

### 3.6 主机处理

- **以后还会加回来**：保留 MachineInventory。主机注册一次长期有效，下次直接从 2.5 开始，不用再装 ISO。
- **交还客户**：`clean` 只停 kubelet、清容器，**不擦盘、不重置 OS**，交还前在 iBMC 中擦除磁盘。删除 `MachineInventory` 对象的方法及是否触发 reset，4.5 文档也未写明，删除前先与研发确认；稳妥顺序是先关机擦盘，再删对象。
- 同步集群仓库：从 `worker/02-worker-pool.yaml` 删除该条目，`worker/05-worker-machine-deployment.yaml` 改回 `replicas: 3`，集群仓库 README 拓扑表删去 worker04。

## 4. 备选：单独节点组

如果鲲鹏要专门承载某类业务（需要固定标签调度）或单独扩缩容，改为单独节点组：独立的 `arm-workloadcluster-kunpeng-pool`、BaremetalMachineTemplate、KubeadmConfigTemplate（在 `node-labels` 中加入鲲鹏标签）和 MachineDeployment（`replicas: 1`，`maxSurge: 0`）。移出时把该组副本数改为 0 即可；标签写在模板中，重装后仍保留。混入现有 Worker 组时，手工打的节点标签在重装后会丢失。写法见 ACP 文档《Manage Nodes on Bare Metal》→ Adding a Worker Node Group。
