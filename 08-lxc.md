# 08 LXC：模板、创建、出网、迁移到 RBD

## 8.1 模板是什么？去哪下载 Debian 12 CT 模板？
你问过“模板是什么”。
- CT 模板 = 用来创建容器 rootfs 的基础镜像（tar.zst 等）
- 更新模板列表：
```bash
pveam update
```
- 列出可用模板：
```bash
pveam available | grep -i debian
```
- 下载 Debian 12：
```bash
pveam download local debian-12-standard_*.tar.zst
```

你曾遇到 `pveam update failed`，日志里出现过 DNS 临时故障：
- `Temporary failure in name resolution`
此时先回到“宿主 DNS/出网排查”（见 [10-故障速查](./10-troubleshooting.md)）。

## 8.2 创建 CT 时网络桥接选什么
- 若要加入 SDN VXLAN 网络：bridge 选 `vnet10`
- 网关 `gw` 填 `10.0.10.1`
- IP：静态填 `10.0.10.11/24`、`10.0.10.12/24` 等

你最终 CT 配置示例：
```ini
net0: name=eth0,bridge=vnet10,firewall=1,gw=10.0.10.1,ip=10.0.10.11/24,type=veth
```

## 8.3 CT 能互通但不能出网
你当时的现象：CT 间 ping OK，但 `apt update` 报解析失败。
处理路径：
1) 确认网关节点做了 SNAT（nftables masquerade）
2) 确认 CT resolv.conf（nameserver）
3) 确认宿主机 ip_forward=1

## 8.4 把 CT rootfs 迁移到共享存储（关键：CephFS 不行，用 RBD）
你踩过的坑：
- 试图 `pct move-volume 100 rootfs cephfs --delete 1`
  - 报：`content type 'rootdir' is not available`

正确做法：
1) 先把 RBD Storage 配好（见 07-ceph.md）
2) 迁移：
```bash
pct move-volume 100 rootfs rbd-storage
```
3) 验证：
```bash
pct config 100 | grep rootfs
pvesm list rbd-storage | grep 100
```
你成功后的样子：
```text
rootfs: rbd-storage:vm-100-disk-0,size=8G
rbd-storage:vm-100-disk-0 raw rootdir ... 100
```

> 你第一次迁移出现过：`Specified filename /var/lib/lxc/100/.copy-volume-1 does not exist` 以及 `storage 'local' does not support containers`。
> 一般是过程被打断或目标 storage/内容类型配置不对。确保：
> - `local` storage 在 `/etc/pve/storage.cfg` 里包含 `rootdir`
> - `rbd-storage` 包含 `rootdir`

## 8.5 LXC“热迁移”
你问过如何实现热迁移：
- **LXC 默认做不到真正 live migration**（PVE HA 对 CT 主要是 stop/start）
- 真正成熟的热迁移是 KVM VM 的 online migrate
- 如果坚持容器“无感”，推荐走：入口 HA + 应用可重连 + 快速漂移（见 09-ha.md）
