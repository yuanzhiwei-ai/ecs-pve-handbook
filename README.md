# PVE on ECS（三节点）安装与避坑手册

> 目标：在 3 台云 ECS 上安装 Proxmox VE（PVE），主要运行 LXC；三节点组集群；通过 SDN(VXLAN) 实现跨节点同二层网段；用 keepalived 做“漂移网关/出口”；用 Ceph(RBD) 做 LXC RootFS 共享存储；最后用 PVE HA 实现容器自动漂移。

本手册整理了在云上部署 PVE 三节点时的推荐做法与常见问题处理思路（覆盖：网络桥接中断、SSH 连不上、PVE Web 不通、pvecm 参数差异、pveam/pve-enterprise 源 401、DNS 解析异常、SDN/VXLAN 后宿主机出网问题、keepalived unicast_src 绑定失败、CephFS vs RBD 内容类型差异、LXC rootfs 迁移到 RBD 的正确姿势、HA 状态 freeze/migrate 的理解）。

## 推荐最终架构
- 三台节点：`node1/02/03`
- 物理网卡：`eth0`（云上通常只有一个网卡）
- 宿主对外桥：`vmbr0`（承载云内私网 IP，如 `<NODE1_LAN_IP>/24`）
- SDN：Zone=VXLAN，VNet=`vnet10`，子网 `10.0.10.0/24`（容器网段）
- “漂移网关”：`10.0.10.1/24` 由 keepalived 在 3 节点间漂移
- NAT 出口：nftables 在持有 `10.0.10.1` 的节点上做 `masquerade` 到 `vmbr0`
- 共享存储：Ceph（24 OSD / 3 MON），用于：
  - RBD Pool `rbd`：给 LXC/VM 的 rootfs（支持 `rootdir`）
  - CephFS：更适合共享目录/ISO/备份（但默认不支持 `rootdir`）
- HA：把 CT 加入 HA（依赖共享存储 + 集群正常 quorum）

## 阅读顺序
1. [01-安装前检查](./01-prereq.md)
2. [02-安装 PVE（云上 Debian → PVE）](./02-install-pve.md)
3. [03-网络：vmbr0 桥接（高风险）](./03-network-bridge.md)
4. [04-组集群 corosync/pvecm](./04-cluster.md)
5. [05-SDN VXLAN：跨节点同二层](./05-sdn-vxlan.md)
6. [06-出口与漂移网关：keepalived + nftables](./06-gateway-nat-keepalived.md)
7. [07-Ceph：三节点 + 8盘/节点（RBD & CephFS）](./07-ceph.md)
8. [08-LXC：模板、创建、出网、迁移到 RBD](./08-lxc.md)
9. [09-HA：让 CT 自动漂移](./09-ha.md)
10. [10-常见故障速查](./10-troubleshooting.md)

## 重要提醒（云上装 PVE 必看）
- **改网桥=最高风险操作**：建议走云厂商 VNC/控制台操作，且提前准备回滚。
- **云上公网/私网分离**：PVE/容器一般绑私网（`172.31.x.x`），公网通过云厂商 NAT/EIP/SLB 转发。
- **不要启用 enterprise 源**（无订阅会 401，且会影响 apt）：用 `pve-no-subscription`。
- **DNS 是最大隐形坑**：你遇到的 `Temporary failure resolving`、`NXDOMAIN`、镜像站解析异常，优先从 `/etc/resolv.conf` 与路由/iptables/nft 排查。
