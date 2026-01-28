# 04 组集群（pvecm/corosync）

> 目标：三节点形成 PVE Cluster（统一管理、共享配置、HA 前提）。

## 4.1 创建集群（在 node1）
```bash
pvecm create pve-cluster
```

你曾遇到：
```text
pvecm create pve-cluster --bindnet0_addr <NODE1_LAN_IP>
Unknown option: bindnet0_addr
```
说明：不同版本/命令参数有差异。处理方式：
```bash
pvecm create --help
```
按 help 支持的参数写。

## 4.2 加入节点（在 node2/03）
在 02/03 上执行（用 01 的管理 IP）：
```bash
pvecm add <NODE1_LAN_IP>
```
按提示输入 root 密码/指纹。

## 4.3 验证集群
```bash
pvecm status
pvecm nodes
```
看到三节点、quorum OK。

## 4.4 集群的“实际用途”
常见问题：“是不是各自操作各自的”。集群的价值在：
- 统一 Web 管理入口
- SDN 统一配置
- 存储（Ceph/RBD/CephFS）与 HA 编排
- 资源迁移/漂移（VM Live migrate、CT HA migrate）

> 注意：集群≠自动共享数据。共享存储（Ceph/NFS 等）要单独配置。
