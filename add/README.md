# 加入：鲲鹏 ARM 物理机作为 worker04 加入 arm-workloadcluster

背景和节点规划见[根目录 README](../README.md)。

所有 `kubectl` 命令都在**本仓库根目录**、已连接 Global 的管理节点上执行，并在同一个 shell 里跑完：变量只在当前 shell 有效，换了终端先重跑第 0 步，再把第 3.4 步的三个 `export` 重跑一遍。标明“鲲鹏上”的命令在鲲鹏的 Live OS 里执行。

## 0. 变量

```bash
export WL=<Workload Cluster 的 kubeconfig 路径>
export NS=cpaas-system
export POOL=arm-workloadcluster-worker-pool
export MD=arm-workloadcluster-worker-deployment
export KP_HOST=arm-workloadcluster-worker04
```

鲲鹏自己的三个值在第 3.4 步取得，取到后马上 `export`，后面的命令和 patch 文件都靠它们：

| 变量 | 含义 | 来源 |
|---|---|---|
| `KP_UUID` | 鲲鹏的 SMBIOS UUID | 鲲鹏上 `dmidecode -s system-uuid` |
| `KP_INV` | 鲲鹏的 MachineInventory 名 | `arm-workloadcluster-worker-arm64-<UUID 小写>`，由 UUID 拼出 |
| `KP_NIC` | 业务网卡名 | 鲲鹏上 `Wired connection 1` 绑定的网卡 |

`KP_INV` 能提前拼出来，是因为 Worker Registration 的 `machineName` 是 `arm-workloadcluster-worker-arm64-${System Information/UUID}`。注册后第 5 步会核对；如果实际名字不一样，以实际名字为准重新 `export`。

## 1. 加入前检查

### 1.1 集群状态

```bash
kubectl -n $NS get clusters.cluster.x-k8s.io,kcp,machinedeployment,machines.cluster.x-k8s.io,baremetalmachine

kubectl -n $NS get machineinventorypool $POOL \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,TOTAL:.status.total,AVAILABLE:.status.available'

kubectl -n $NS get cm elemental-image-catalog \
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
- **DNS**：如果现有节点不用 `8.8.8.8`，或内网访问不了 `8.8.8.8`，第 3.2 步改用现有节点的 DNS。DNS 不通不影响装系统和 join（Registry、VIP 都是 IP），但 CoreDNS 调度到该节点时外部域名会解析超时；Global 平台地址如果是域名，注册阶段也需要能解析。

### 1.4 iBMC / 硬件

- UEFI 启动；能读到 SMBIOS（`dmidecode -s system-uuid` 有值，且与现有 6 台不重复）。
- 系统盘做好 RAID，建议 ≥ 100 GiB；旧 OS 盘先擦除，确保从 ISO 启动而不是旧系统。
- 在 BIOS/BMC 中把时钟设为 UTC，与现有节点误差 ≤ 10 秒。
- 业务网卡尽量用单网卡；如需 bond，先与研发确认 4.4.1 Provider 能否在 `observedNetwork` 中识别 bond。

## 2. 生成 Worker ISO

复用现有 Worker Registration，不新建。先看现有 SeedImage 的下载地址还在不在：

```bash
kubectl -n $NS get machineregistration arm-workloadcluster-worker-registration   # 应该存在
kubectl -n $NS get seedimage arm-workloadcluster-worker-registration-iso \
  -o custom-columns='REASON:.status.conditions[?(@.type=="SeedImageReady")].reason,URL:.status.downloadURL,SUM:.status.checksumURL'
```

`URL` 为空表示 240 分钟后已被清理，只删 SeedImage 重建，**不要删 MachineRegistration**：

```bash
kubectl -n $NS delete seedimage arm-workloadcluster-worker-registration-iso
kubectl apply --dry-run=server -f add/01-worker-seedimage.yaml
kubectl apply -f add/01-worker-seedimage.yaml
kubectl -n $NS wait seedimage/arm-workloadcluster-worker-registration-iso \
  --for=condition=SeedImageReady --timeout=30m
```

上面第一条命令里 Registration 返回 NotFound 时，先 `kubectl apply -f add/00-worker-registration.yaml`，再 apply SeedImage。

`SeedImageReady=True` 后重新执行上面的 `get seedimage` 拿 `URL` 和 `SUM`，下载并用 checksum 校验。新 URL 4 小时后失效，拿到后尽快开始第 3 步。

## 3. 从 ISO 启动并配置网络

### 3.1 启动 Live OS

在 iBMC 虚拟介质挂载 ISO，设置光驱优先启动，开机进入 ARM64 Live OS。

### 3.2 配置静态 IP（鲲鹏上）

先确认 `Wired connection 1` 绑定的是规划的业务网卡（看 DEVICE 列）。物理机多网卡时编号 1 不一定是业务网卡，绑错就改对应编号的连接：

```bash
nmcli connection show
```

配置最终 IP（Provider 重装节点时沿用 `observedNetwork` 记录的地址，所以这里直接配最终 IP）：

```bash
nmcli connection modify "Wired connection 1" ipv4.method manual \
  ipv4.addresses 10.243.166.153/28 ipv4.gateway 10.243.166.145 \
  ipv4.dns 8.8.8.8 ipv4.ignore-auto-dns yes
nmcli connection up "Wired connection 1"
ip -4 addr; ip route
```

### 3.3 测连通性（鲲鹏上）

在等待注册前先测，提前暴露防火墙问题：

```bash
ping -c3 10.243.166.145
curl -k -m5 https://10.243.166.5:11443/v2/          # 200 或 401 都表示可达
curl -k -m5 https://10.243.166.138:6443/healthz
curl -k -m5 -o /dev/null -w '%{http_code}\n' https://<GLOBAL_PLATFORM_ADDRESS>/
ping -c3 10.243.166.133
```

任一不通，先找网络组处理，不要继续。

### 3.4 记下 UUID 和网卡

鲲鹏上：

```bash
sudo dmidecode -s system-uuid
nmcli -g GENERAL.DEVICES connection show "Wired connection 1"
```

管理节点上，把两个输出填进去：

```bash
export KP_UUID=<上面的 UUID>
export KP_INV=arm-workloadcluster-worker-arm64-$(echo "$KP_UUID" | tr 'A-Z' 'a-z')
export KP_NIC=<上面的网卡名>
echo "KP_INV=$KP_INV KP_NIC=$KP_NIC"
```

## 4. 选择系统盘并安装（鲲鹏上）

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

> 如果 Inventory 停在 `status.install.phase=AwaitingTarget`，说明 Provider 已是 4.5 的选盘方式，软链接无效。在管理节点上改用注解选盘：
>
> ```bash
> kubectl -n $NS get machineinventories.elemental.cattle.io $KP_INV \
>   -o jsonpath='{range .status.install.candidates[*]}{.id}{"\t"}{.eligible}{"\t"}{.path}{"\t"}{.sizeBytes}{"\n"}{end}'
> kubectl -n $NS annotate machineinventories.elemental.cattle.io $KP_INV \
>   baremetal.alauda.io/install-target-device=<disk-id>
> ```

## 5. 核对 Inventory

```bash
kubectl -n $NS get machineinventories.elemental.cattle.io $KP_INV \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,PLAN:.status.plan.state,ARCH:.metadata.labels.os\.baremetal\.alauda\.io/arch,OS:.metadata.labels.os\.baremetal\.alauda\.io/id,POOL:.metadata.annotations.baremetal\.alauda\.io/pool,NIC:.spec.observedNetwork.interfaces[*].name'
```

要求：

- `READY=True`，`PLAN=Applied`；
- `ARCH=arm64`，`OS=alaudaos.k.25`；
- `POOL` 为空（`<none>`）；
- `NIC` 里包含 `$KP_NIC`；
- 系统已从硬盘启动，IP 为 `10.243.166.153`。

返回 NotFound 时，列出全部 Inventory，找到 UUID 对得上的那一条，用它的名字重新 `export KP_INV=...`：

```bash
kubectl -n $NS get machineinventories.elemental.cattle.io -o name | grep -i "$KP_UUID"
```

## 6. 追加到 Worker Pool

patch 文件里的 `<KP_INV>`、`<KP_NIC>` 不要手改，用变量渲染出一份临时文件再 patch：

```bash
: "${KP_INV:?KP_INV 未设置}" "${KP_NIC:?KP_NIC 未设置}"
sed -e "s/<KP_INV>/$KP_INV/g" -e "s/<KP_NIC>/$KP_NIC/g" \
  add/02-worker-pool-add-kunpeng.patch.yaml > /tmp/kp-add-pool.yaml
grep -v '^#' /tmp/kp-add-pool.yaml   # 看一眼替换结果

# 先 dry-run，输出 patch 之后的完整列表，应该是原来 3 台 + 鲲鹏
kubectl -n $NS patch machineinventorypool $POOL --type=json \
  --patch-file /tmp/kp-add-pool.yaml --dry-run=server \
  -o jsonpath='{range .spec.machineInventories[*]}{.name}{"\t"}{.hostname}{"\t"}{.networkDevice}{"\n"}{end}'

kubectl -n $NS patch machineinventorypool $POOL --type=json \
  --patch-file /tmp/kp-add-pool.yaml

kubectl -n $NS get machineinventorypool $POOL \
  -o custom-columns='READY:.status.conditions[?(@.type=="Ready")].status,TOTAL:.status.total,AVAILABLE:.status.available'
```

要求：`READY=True`、`TOTAL=4`、`AVAILABLE=1`。

## 7. 副本数 3 → 4

```bash
kubectl -n $NS patch machinedeployment $MD --type=merge \
  --patch-file add/03-worker-md-replicas-4.patch.yaml
kubectl -n $NS get baremetalmachine -w
```

新 BaremetalMachine 依次经过 `Pending → Allocated → Reprovisioning → Running`；Reprovisioning 会用 catalog 中的 rootfs 重写 OS。Pool 中只有这一台空闲，所以一定分配到鲲鹏。

## 8. 验收

```bash
kubectl --kubeconfig $WL get nodes -o wide
kubectl --kubeconfig $WL get node $KP_HOST \
  -o custom-columns='NAME:.metadata.name,ARCH:.status.nodeInfo.architecture,ROLE:.metadata.labels.kube-ovn/role'
kubectl --kubeconfig $WL -n kube-system get pods -o wide --field-selector spec.nodeName=$KP_HOST
```

要求：`worker04` `Ready`、`arm64`、IP `10.243.166.153`、`kube-ovn/role=worker`；节点上的 kube-ovn-cni、ovs-ovn 等 Pod 正常。再调度一个测试 Pod 到该节点，验证 Pod↔Pod（跨网段节点）、Pod→Service、外部域名解析。

## 9. 同步集群仓库

- `worker/02-worker-pool.yaml`：追加 `$KP_INV` / `arm-workloadcluster-worker04` / `$KP_NIC` 的实际值；
- `worker/05-worker-machine-deployment.yaml`：`replicas: 4`；
- 集群仓库 README 拓扑表：增加 `Worker 4 | arm-workloadcluster-worker04 | 10.243.166.153`（网段 .144/28，网关 .145）。

## 10. 加入失败的回退

BaremetalMachine 进入 `Failed` 时，先记录原因再处理：

```bash
kubectl -n $NS get baremetalmachine <NAME> -o jsonpath='{.status.conditions}{"\n"}'
# 鲲鹏上
journalctl -u elemental-system-agent --no-pager | tail -200
```

常见原因：防火墙未放通 11443/6443（见 1.2）、`ImageCatalogMiss`、网卡名不对。记录后按 [remove/README.md](../remove/README.md) 第 0 步和第 3–5 步回到 3 副本并把它移出 Pool。
