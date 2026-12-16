# Hadoop on Kubernetes 本地存储技术预研报告

- 日期：2026-12-16
- 状态：预研，待 PoC 验证
- 范围：裸金属 Kubernetes 中 HDFS、YARN 及云原生计算组件的存储选型
- 假设：多节点、独立数据盘，HDFS 负责数据冗余；实际硬件、版本和 SLA 尚未确定。

## 1. 摘要与结论

建议采用分层存储，而非全平台统一使用分布式块存储。专用 HDFS 大容量节点优先评估 Local PV + Local Static Provisioner + JBOD；混合业务、多租户及动态容量需求优先评估 TopoLVM；OpenEBS LocalPV LVM 是直接替代方案。Longhorn/Ceph RBD 可用于需要存储级跨节点恢复的元数据数据库及通用服务，但不建议默认作为 HDFS DataNode 的三副本底层。

此结论是架构推导，不是性能实测结果。

## 2. 背景与目标

将 Hadoop 融入 Kubernetes，需要解决持久化、节点拓扑、磁盘级故障隔离、数据本地性、容量调度及自动化运维。HDFS 已提供块复制、校验、机架感知、再均衡和副本恢复；底层不必重复实现同等级复制。预研目标是降低 I/O 与容量放大，同时保留可验证的故障恢复能力。

## 3. 候选方案对比

| 方案 | 供给方式 | 冗余 | 磁盘隔离 | 扩容 | 适用场景 |
|---|---|---|---|---|---|
| TopoLVM | CSI 动态 LVM | 无跨节点复制 | 取决于 VG/LV 布局 | 支持 | 混合集群、动态 PVC |
| OpenEBS LocalPV LVM | CSI 动态 LVM | 无跨节点复制 | 取决于 VG/LV 布局 | 支持 | OpenEBS 体系、本地存储 |
| Local PV + Static Provisioner | 自动发现预备磁盘，静态 PV | 无 | 一盘一卷时清晰 | 需人工规划，非通用 CSI 扩容 | 专用大容量 HDFS |
| OpenEBS LocalPV Hostpath / Local Path | 动态目录 | 无 | 默认较弱 | 依实现 | 测试、轻量业务 |
| OpenEBS LocalPV ZFS | CSI 动态 | 无跨节点复制 | 取决于池布局 | 支持 | 需要压缩、校验、快照的本地业务 |
| Longhorn | CSI 分布式块 | 多副本 | 取决于副本调度 | 支持 | 通用有状态服务 |
| Rook-Ceph | CSI 分布式块/文件 | 多副本或适用的 EC 池 | CRUSH 故障域 | 支持 | 统一存储平台 |
| OpenEBS Mayastor | CSI 分布式块 | 多副本 | 取决于池布局 | 按版本确认 | 高性能分布式块存储 |
| NFS | 网络文件 | 依赖后端 | 依赖后端 | 依赖实现 | 共享目录，不作为默认 HDFS 数据盘 |

功能兼容性须以锁定版本的官方文档及 PoC 为准；不对不同引擎作未经测试的性能排名。

## 4. TopoLVM 原理

物理盘 PV → 卷组 VG → 逻辑卷 LV → CSI PV/PVC → Pod 文件系统。Controller 处理 CSI 请求，LogicalVolume CR 记录期望状态，节点组件调用 lvmd 管理 LVM。业务 I/O 直接走本地块设备，而非经过 Controller。

StorageClass 使用 WaitForFirstConsumer，使调度与存储拓扑协调；容量感知可使用 CSIStorageCapacity 或适用版本的 TopoLVM 调度扩展。卷创建后绑定节点，节点永久损坏时不能将原卷直接迁移到其他节点。

## 5. 推荐架构

```mermaid
flowchart TD
  A[Hive / Trino / Spark / Flink] --> B[HDFS]
  B --> N[NameNode Active / Standby]
  N --> J[JournalNode quorum + ZKFC/ZooKeeper]
  B --> D1[DataNode A]
  B --> D2[DataNode B]
  B --> D3[DataNode C]
  D1 --> L1[独立 HDD PV / LV]
  D2 --> L2[独立 HDD PV / LV]
  D3 --> L3[独立 HDD PV / LV]
  A --> S[本地 NVMe Shuffle / Spill]
  A --> M[Metastore DB / 通用服务]
  M --> R[Longhorn / Ceph RBD 或数据库自身 HA]
```

| 组件 | 推荐存储与部署 |
|---|---|
| DataNode | StatefulSet，Local PV 或 TopoLVM HDD，多独立数据目录 |
| NameNode | Active/Standby，各自持久卷；SSD，本地或可靠分布式块存储 |
| JournalNode | 至少三个独立故障域，SSD 持久化 |
| ZooKeeper | 独立节点分布、SSD 持久化 |
| YARN NodeManager | 专用本地 SSD/NVMe 临时目录 |
| ResourceManager | HA，按配置选择状态存储 |
| Hive Metastore DB | 数据库 HA 或可靠分布式块存储，独立备份 |
| Spark/Flink 计算 | emptyDir 或本地 NVMe PVC；持久 checkpoint 使用 HDFS/S3 |

## 6. 磁盘与调度设计

- DataNode 使用独立磁盘文件系统（如 XFS）或一盘一 VG/LV，避免无冗余跨盘 LV 将单盘故障扩大到整个卷。
- 每个 DataNode 挂载多个独立 PVC，对应 dfs.datanode.data.dir；根据业务容忍度配置 dfs.datanode.failed.volumes.tolerated，并验证故障时行为。
- TopoLVM 优先 Thick Provisioning；按 HDD/SSD/NVMe 及物理故障域设置 DeviceClass。每盘独立类别会增加配置成本，应与静态 Local PV 比较。
- StorageClass 建议 WaitForFirstConsumer、Retain；Retain 需要明确回收审批与清理流程，不能替代备份。
- DataNode 使用专用节点标签、污点容忍及 hostname 级强反亲和性，HDFS 另行配置 Rack Awareness。多 PVC 必须同时在同一节点满足容量约束；验证调度器对同类多个 PVC 的合计容量判断与并发竞争。
- 节点替换必须处理 StatefulSet 保留的本地 PVC；不能假设自动跨节点迁移。DataNode hostname、DNS、advertised address 及客户端连通性需验证。
- 数据本地性：YARN 原生调度与 K8s 调度存在双层资源管理；Spark on K8s 不天然保证 HDFS block-local，需测量远程读取比例。

### 6.1 StorageClass 示例（待版本验证）

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: topolvm-hdd1
provisioner: topolvm.io
parameters:
  topolvm.io/device-class: hdd1
  csi.storage.k8s.io/fstype: xfs
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

需预先准备 hdd1 对应的独立 VG 并配置 lvmd。StatefulSet 的 volumeClaimTemplates 可分别引用 hdd1、hdd2 等 StorageClass；每个模板对应一个挂载路径。此示例不是完整部署清单。

## 7. 容量与网络成本

假设有效数据 100 TB，不考虑压缩、元数据、预留及快照：

| HDFS 策略 | 底层冗余 | 理论物理占用 |
|---|---|---:|
| 三副本 | 本地单份 | 300 TB |
| 三副本 | Longhorn 双副本 | 600 TB |
| 三副本 | Longhorn/Ceph 三副本 | 900 TB |
| RS-6-3 EC | 本地单份 | 150 TB |

规划可用容量 = 原始磁盘容量 × (1 - 预留比例) / (HDFS 冗余倍数 × 底层冗余倍数)。

例如 10 台 × 8 盘 × 12 TB = 960 TB；预留 20% 后，本地三副本约 256 TB，双层三副本约 85.3 TB，RS-6-3 约 512 TB。以上为十进制理论值，实际受故障域、盘间不均衡及文件大小影响。RS-6-3 至少需要九个 DataNode，并需评估机架布局、编码 CPU 和重建网络；不默认适用于所有数据。

双层同步复制会放大网络和写入工作量，但实际网络流量不等于磁盘倍数，需实测。

## 8. 故障恢复与运维

| 故障 | 预期处理 |
|---|---|
| Pod 重启 | 原节点重新挂载保留 PVC |
| 单盘故障 | 隔离故障卷，验证 DataNode 容忍配置，HDFS 重建欠副本 |
| 节点永久故障 | 确认健康副本，提供新节点/新卷，重建 DataNode，等待 HDFS 恢复 |
| 计划下线 | HDFS Decommission 完成后再迁移或回收 |
| NameNode 故障 | 验证 QJM quorum、ZKFC 切换、客户端恢复 |
| 容量不足 | 扩盘或扩节点，HDFS Balancer/DiskBalancer 按需使用 |

不得仅依据 Kubernetes Pod Ready 判定数据安全。回收 PVC 前应核对 HDFS 健康状态、故障域和恢复方案。多副本不替代独立备份；NameNode 元数据及外部数据库需定期备份与恢复演练。

监控：Missing Blocks、Low Redundancy Blocks、Failed Volumes、Live/Dead DataNodes、容量倾斜、SMART、磁盘延迟、网络带宽、VG Free、PVC Pending、CSI 错误、NameNode/JN quorum 状态。

## 9. PoC 计划与验收

使用同规格节点及磁盘，锁定 Kubernetes、Hadoop、CSI、内核、文件系统版本。候选至少包含独立磁盘 Local PV、TopoLVM、OpenEBS LVM；Longhorn 可作为分布式对照组。记录 HDFS 复制策略、底层副本数和资源配置；同保护级别比较，同时单独报告不同冗余架构的成本。

| 测试 | 方法 | 验收依据 |
|---|---|---|
| 本地基线 | fio 顺序读写、4K 随机及 fsync | 吞吐、IOPS、P95/P99、CPU |
| HDFS 吞吐 | TestDFSIO 多并发读写 | 聚合吞吐、网络、CPU |
| 计算负载 | TeraSort / Spark Shuffle | 完成时间、spill、远程读比例 |
| 动态供给 | 多 PVC 并发申请、扩容 | 成功率、调度耗时、容量准确性 |
| 故障恢复 | 隔离测试集群模拟单盘/单节点故障 | Missing Blocks、恢复时间、性能衰减 |
| HA | NameNode 切换、JournalNode 故障 | 客户端恢复与元数据一致性 |
| 运维 | 节点替换、盘替换、退役、版本升级 | 流程可重复、无误删 |
| 长稳 | 持续混合负载、容量水位变化 | 错误率、资源使用、尾延迟 |

测试仅使用独立测试数据和环境。初步硬性门槛：设计容忍范围内无永久丢块、数据校验通过、故障恢复流程可重复；具体吞吐、RTO/RPO、容量水位和 SLA 阈值由业务方确定。当前没有实测数据，不能判定性能达标。

## 10. 演进路线与决策

1. 专用 HDFS 集群：Local PV + JBOD 与 TopoLVM 一盘一 VG 做对照 PoC，优先物理故障隔离与可维护性。
2. 混合大数据平台：TopoLVM 作为统一动态本地 CSI，OpenEBS LVM 为备选。
3. 通用状态服务：单独部署 Longhorn/Ceph 或数据库级 HA，避免与 HDFS 争用物理盘。
4. 新建平台：评估 HDFS + Spark/Flink 原生 K8s，减少 YARN 双层调度；若业务允许存算分离，另行评估 S3 兼容对象存储、Apache Ozone 与 Iceberg/Paimon/Hudi。对象存储不是 HDFS 的无条件等价替代，需验证语义、提交协议、安全和迁移成本。

待确认：节点数及机架、每节点磁盘配置、数据规模及增长率、网络带宽、Hadoop/K8s 版本、Kerberos 与网络设计、可用性目标、现有 YARN 作业依赖。最终选型在 PoC 后形成 ADR。

## 11. 参考资料

- [TopoLVM](https://github.com/topolvm/topolvm)
- [OpenEBS LocalPV LVM](https://github.com/openebs/lvm-localpv)
- [Local Static Provisioner](https://github.com/kubernetes-sigs/sig-storage-local-static-provisioner)
- [Kubernetes Storage Capacity](https://kubernetes.io/docs/concepts/storage/storage-capacity/)
- [Kubernetes Local Volumes](https://kubernetes.io/docs/concepts/storage/volumes/#local)
- [HDFS Architecture](https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html)
- [HDFS HA with QJM](https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/HDFSHighAvailabilityWithQJM.html)
- [HDFS Erasure Coding](https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html)
- [Longhorn](https://longhorn.io/docs/)
- [Rook](https://rook.io/docs/rook/latest/)
- [Spark on Kubernetes](https://spark.apache.org/docs/latest/running-on-kubernetes.html)
- [Apache Ozone](https://ozone.apache.org/)

参考链接用于后续锁定版本核查，本报告未执行现场测试。
