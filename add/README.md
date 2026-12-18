# 加入：鲲鹏 worker04 加入 arm-workloadcluster

前提（防火墙放通、硬件准备）和节点规划见[根目录 README](../README.md)。

分三段做：

| 阶段 | 在哪里 | 步骤 |
|---|---|---|
| 一、提前准备 OS 镜像 | 管理节点 | 第 1 步，可以提前一天做 |
| 二、鲲鹏装机 | iBMC 和鲲鹏 Live OS | 第 2–3 步 |
| 三、加入集群 | 管理节点 | 第 4–7 步 |

管理节点上的 `kubectl` 命令在本仓库根目录执行。

## 0. 填值

管理节点上（`KP_NIC`、`KP_INV` 到第 4 步再填）：

```bash
export ISO_DIR=/root/baremetal-worknode-add      # ISO 存放目录
export WL=          # Workload Cluster 的 kubeconfig 路径
export KP_NIC=      # 鲲鹏业务网卡名，例如 enp1s0
export KP_INV=      # 鲲鹏注册后的 Inventory 名：arm-workloadcluster-worker-arm64-<UUID>，第 3 步装完后才有

export NS=cpaas-system POOL=arm-workloadcluster-worker-pool \
       MD=arm-workloadcluster-worker-deployment KP_HOST=arm-workloadcluster-worker04
```

鲲鹏上的命令里只有一个空要填：`<系统盘 ID>`（`/dev/disk/by-id/` 下的名字）。

## 一、提前准备 OS 镜像

### 1. 生成 ISO，下载到 `$ISO_DIR`

```bash
kubectl -n $NS delete seedimage arm-workloadcluster-worker-registration-iso --ignore-not-found
kubectl apply -f add/01-worker-seedimage.yaml
kubectl -n $NS wait seedimage/arm-workloadcluster-worker-registration-iso \
  --for=condition=SeedImageReady --timeout=30m

URL=$(kubectl -n $NS get seedimage arm-workloadcluster-worker-registration-iso -o jsonpath='{.status.downloadURL}')
SUM=$(kubectl -n $NS get seedimage arm-workloadcluster-worker-registration-iso -o jsonpath='{.status.checksumURL}')
mkdir -p $ISO_DIR && cd $ISO_DIR
curl -kfL -o worker-arm64.iso "$URL"
echo "$(curl -kfsL "$SUM" | awk '{print $1}')  worker-arm64.iso" | sha256sum -c -    # 应输出 OK
cd -
```

得到 `$ISO_DIR/worker-arm64.iso`。

- 4 小时的时限只针对下载地址。ISO 下载到本地后，只要 MachineRegistration 不删，就一直能用，可以提前准备好。
- 重新执行这一步会删掉旧的 SeedImage，再生成一份新的。已经下载的 ISO 不受影响。
- `add/00-worker-registration.yaml` 在部署集群时已经 apply 过，不用再 apply。

## 二、鲲鹏装机

### 2. 从 ISO 启动并配 IP（iBMC、鲲鹏上）

把 `$ISO_DIR/worker-arm64.iso` 拷到打开 iBMC 控制台的电脑上（或放到 iBMC 能访问的 NFS/CIFS/HTTP 地址），在 iBMC 虚拟介质中挂载，设光驱优先启动。进入 Live OS 后：

```bash
nmcli connection modify "Wired connection 1" ipv4.method manual \
  ipv4.addresses 10.243.166.153/28 ipv4.gateway 10.243.166.145 \
  ipv4.dns 8.8.8.8 ipv4.ignore-auto-dns yes
nmcli connection up "Wired connection 1"
```

### 3. 指定系统盘，等安装完成（鲲鹏上）

```bash
sudo ln -sf /dev/disk/by-id/<系统盘 ID> /dev/elemental-install-target
```

主机会自动注册、装系统、弹出 ISO 并重启（ISO 没弹出就在 iBMC 手动卸载，改硬盘启动）。装完后 `cpaas-system` 里会出现名为 `arm-workloadcluster-worker-arm64-<UUID>` 的 Inventory，把它的名字填进 `KP_INV`。

## 三、加入集群

### 4. 加入 Worker Pool

```bash
sed -e "s/<KP_INV>/$KP_INV/g" -e "s/<KP_NIC>/$KP_NIC/g" \
  add/02-worker-pool-add-kunpeng.patch.yaml > /tmp/kp-add-pool.yaml
kubectl -n $NS patch machineinventorypool $POOL --type=json --patch-file /tmp/kp-add-pool.yaml
```

### 5. 副本数 3 → 4

```bash
kubectl -n $NS patch machinedeployment $MD --type=merge \
  --patch-file add/03-worker-md-replicas-4.patch.yaml
kubectl -n $NS get baremetalmachine -w      # 等新的那台到 Running
```

新机器会经过 `Pending → Allocated → Reprovisioning → Running`。Reprovisioning 会重写一次 OS，物理机重启自检较慢，要等一段时间。

### 6. 验收

```bash
kubectl --kubeconfig $WL get node $KP_HOST -o wide
```

要求：`Ready`，IP `10.243.166.153`，架构 `arm64`。

### 7. 同步集群仓库

- `worker/02-worker-pool.yaml`：追加 `KP_INV` / `arm-workloadcluster-worker04` / `KP_NIC`；
- `worker/05-worker-machine-deployment.yaml`：`replicas: 4`；
- 集群仓库 README 拓扑表：增加 `Worker 4 | arm-workloadcluster-worker04 | 10.243.166.153`。

## 出问题时

**第 1 步 `curl` 下载失败**：管理节点访问不到下载地址时，在能访问 Global 平台的电脑上用浏览器打开 `$URL` 下载，再拷到 `$ISO_DIR`。

**第 3 步迟迟不注册或装不上**：先在鲲鹏上测网络，任一不通就找网络组：

```bash
curl -k -m5 https://10.243.166.5:11443/v2/          # 200 或 401 都算通
curl -k -m5 https://10.243.166.138:6443/healthz
curl -k -m5 -o /dev/null -w '%{http_code}\n' https://<Global 平台地址>/
```

**Live OS 里看不到业务网卡或 RAID 卷**（`nmcli device status`、`lsblk -d`）：ISO 缺这块硬件的驱动，改 SeedImage 解决不了，找研发要带驱动的镜像。

**Inventory 停在 `AwaitingTarget`**：说明 Provider 用的是 4.5 的选盘方式，软链接无效，改用注解：

```bash
kubectl -n $NS annotate machineinventories.elemental.cattle.io $KP_INV \
  baremetal.alauda.io/install-target-device=<系统盘 ID>
```

**BaremetalMachine 变成 `Failed`**：记下原因，再按 [remove/README.md](../remove/README.md) 回到 3 副本并移出 Pool。

```bash
kubectl -n $NS get baremetalmachine <NAME> -o jsonpath='{.status.conditions}{"\n"}'
journalctl -u elemental-system-agent --no-pager | tail -200     # 鲲鹏上
```
