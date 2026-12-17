# 鲲鹏 ARM 物理机作为 Worker 加入 / 移出 arm-workloadcluster

本仓库是在 `arm-workloadcluster`（ACP 4.4.1，Bare Metal Provider，`alaudaos.k.25`）已经运行的前提下，把一台客户提供的鲲鹏 ARM64 物理机作为第 4 台 Worker 加入集群，以及之后把它移出集群的执行单。

| 要做的事 | 执行单 |
|---|---|
| 加入 | [add/README.md](add/README.md) |
| 移出 | [remove/README.md](remove/README.md) |

集群的部署清单和完整安装流程在 [baremetal-workloadcluster-arm](https://github.com/codingxxyu/baremetal-workloadcluster-arm) 仓库（下称“集群仓库”），执行单引用的 `worker/...` 文件和 README 章节都在那里。

依据：ACP 文档《Manage Nodes on Bare Metal》《Register Hosts》《Communication Matrix》（docs.alauda.io/container_platform/4.5，2026-12-04 取得）。离线文档只有 4.5，选系统盘的方式在 4.4.1 与 4.5 之间不同，执行单沿用集群仓库 README 的 4.4.1 做法（软链接），并注明 4.5 的做法。

## 节点规划

| 项目 | 值 |
|---|---|
| 主机名 | `arm-workloadcluster-worker04` |
| 节点 IP | `10.243.166.153/28` |
| 网段 | `10.243.166.144/28`（可用 .146–.158） |
| 网关 | `10.243.166.145` |
| DNS | `8.8.8.8`（待确认，见 add/README.md 1.3） |
| Live ISO 连接名 | `Wired connection 1`（先确认它绑定的网卡，见 add/README.md 3.2） |
| 所属节点组 | 现有 Worker 组：`arm-workloadcluster-worker-pool` / `arm-workloadcluster-worker-deployment` |
| MachineDeployment 副本数 | 加入后 3 → 4，移出后 4 → 3 |

不需要：新建 MachineRegistration、手工创建 MachineInventory、新建 Pool、修改 `elemental-image-catalog`（同为 arm64 / K25 / `v1.35.6-acp.9`）。

## 文件

| 文件 | 用途 | 执行方式 |
|---|---|---|
| `add/00-worker-registration.yaml` | 现有 Worker MachineRegistration，仅作参考 | 只在 Registration 不存在时 `apply` |
| `add/01-worker-seedimage.yaml` | Worker SeedImage，生成 ARM64 ISO | `apply`（过期时先删 SeedImage 再 `apply`） |
| `add/02-worker-pool-add-kunpeng.patch.yaml` | 把鲲鹏追加到 Worker Pool | 渲染变量后 `patch --type=json` |
| `add/03-worker-md-replicas-4.patch.yaml` | 副本数 3 → 4 | `patch --type=merge` |
| `remove/01-machine-delete-annotation.patch.yaml` | 给鲲鹏的 Machine 打删除标记 | `patch --type=merge` |
| `remove/02-worker-md-replicas-3.patch.yaml` | 副本数 4 → 3 | `patch --type=merge` |
| `remove/03-worker-pool-remove-kunpeng.patch.yaml` | 把鲲鹏从 Worker Pool 移除 | 渲染变量后 `patch --type=json` |

执行约定：

- 两份执行单的第 0 步都先 `export` 变量（`KP_INV`、`KP_NIC`、`MACHINE`、`KP_IDX` 等），后面的命令直接用变量，不用逐条改名字。
- 带 `<KP_...>` 占位符的 patch 文件不手改：执行单里用 `sed` 把变量值渲染到 `/tmp/kp-*.yaml`，先 `--dry-run=server` 看结果，再正式 patch。仓库里的文件始终保持占位符原样。
- Pool 用 patch 而不是 apply 整个对象，避免覆盖现有 3 台 Worker 的条目。
- Machine 写成 `machines.cluster.x-k8s.io` 全名，避免和平台其他同名资源混淆。

## 备选：单独节点组

如果鲲鹏要专门承载某类业务（需要固定标签调度）或单独扩缩容，改为单独节点组：独立的 `arm-workloadcluster-kunpeng-pool`、BaremetalMachineTemplate、KubeadmConfigTemplate（在 `node-labels` 中加入鲲鹏标签）和 MachineDeployment（`replicas: 1`，`maxSurge: 0`）。移出时把该组副本数改为 0 即可；标签写在模板中，重装后仍保留。混入现有 Worker 组时，手工打的节点标签在重装后会丢失。写法见 ACP 文档《Manage Nodes on Bare Metal》→ Adding a Worker Node Group。
