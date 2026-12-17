# 鲲鹏 ARM 物理机作为 Worker 加入 / 移出 arm-workloadcluster

把一台客户提供的鲲鹏 ARM64 物理机作为第 4 台 Worker 加入 `arm-workloadcluster`（ACP 4.4.1，Bare Metal Provider，`alaudaos.k.25`），以及之后把它移出。

| 要做的事 | 执行单 |
|---|---|
| 加入 | [add/README.md](add/README.md) |
| 移出 | [remove/README.md](remove/README.md) |

每份执行单开头是“填值”一节，把空填上，后面的命令按顺序复制执行即可。带 `<KP_...>` 的 patch 文件不用手改，执行单里的 `sed` 会把填的值替换进去。

集群的部署清单和完整安装流程在 [baremetal-workloadcluster-arm](https://github.com/codingxxyu/baremetal-workloadcluster-arm) 仓库（下称“集群仓库”）。依据：ACP 文档《Manage Nodes on Bare Metal》《Register Hosts》《Communication Matrix》（docs.alauda.io/container_platform/4.5，2026-12-04 取得）。

## 节点规划

| 项目 | 值 |
|---|---|
| 主机名 | `arm-workloadcluster-worker04` |
| 节点 IP | `10.243.166.153/28`，网关 `10.243.166.145` |
| 所属节点组 | 现有 Worker 组：`arm-workloadcluster-worker-pool` / `arm-workloadcluster-worker-deployment` |
| 副本数 | 加入后 3 → 4，移出后 4 → 3 |

## 加入前提

**网络放通**：鲲鹏在 `10.243.166.144/28`，和现有节点（.130–.135、VIP .138）、Registry（.5）不在同一网段。最省事的申请方式是 `.144/28` 与现有节点网段之间全部放通；只放通 443 时，主机能注册，但会在装系统或 join 时失败。需要的端口：

| 方向 | 端口 |
|---|---|
| .153 → Global 平台地址 | TCP 443 |
| .153 → .5（Registry） | TCP 11443 |
| .153 → .138（VIP） | TCP 6443 |
| .153 → .130–.132 | TCP 6641、6642 |
| .153 ↔ .130–.135 | UDP 6081、TCP 10250 |
| .153 → NTP | UDP 123 |

**硬件**：UEFI 启动；系统盘做好 RAID（≥ 100 GiB），旧系统盘先擦除；BIOS 时钟设为 UTC；业务网卡用单网卡。

## 文件

| 文件 | 用途 |
|---|---|
| `add/00-worker-registration.yaml` | 现有 Worker Registration，仅作参考，不用 apply |
| `add/01-worker-seedimage.yaml` | 生成 ARM64 ISO |
| `add/02-worker-pool-add-kunpeng.patch.yaml` | 把鲲鹏加入 Worker Pool |
| `add/03-worker-md-replicas-4.patch.yaml` | 副本数 3 → 4 |
| `remove/01-machine-delete-annotation.patch.yaml` | 给鲲鹏的 Machine 打删除标记 |
| `remove/02-worker-md-replicas-3.patch.yaml` | 副本数 4 → 3 |
| `remove/03-worker-pool-remove-kunpeng.patch.yaml` | 把鲲鹏移出 Worker Pool |

## 备选：单独节点组

如果鲲鹏要专门承载某类业务（需要固定标签调度）或单独扩缩容，改为单独节点组：独立的 Pool、BaremetalMachineTemplate、KubeadmConfigTemplate（在 `node-labels` 中加入鲲鹏标签）和 MachineDeployment（`replicas: 1`，`maxSurge: 0`）。移出时把该组副本数改为 0 即可。混入现有 Worker 组时，手工打的节点标签在重装后会丢失。写法见 ACP 文档《Manage Nodes on Bare Metal》→ Adding a Worker Node Group。
