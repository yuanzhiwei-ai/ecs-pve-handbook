# 05 SDN(VXLAN)：跨节点同二层（VNet/Subnet 填法）

> 目标：让不同节点上的 CT 仍在同一个二层网段（例如 `10.0.10.0/24`），彼此互通，且迁移后 IP 不变。

## 5.1 为什么用 SDN VXLAN
你期望：
- 容器跨节点保持同二层、IP 不变
- 任意节点都能访问同一份数据（共享存储）

网络侧：VXLAN 解决二层扩展；存储侧：Ceph/RBD 解决共享。

## 5.2 建议的命名与参数
- Zone：`vxlan-zone`
- VNet：`vnet10`
- Subnet：`10.0.10.0/24`
- VXLAN ID：建议固定一个（例如 `10010`）
- Peers：填写三台节点的 **vmbr0 私网 IP**（如 `<NODE1_LAN_IP>/205/206`）

> 你日志里出现过：
> `vxlan id 10010 ... dstport 4789 mtu 1450`
> 云上常见 MTU 1500，VXLAN 需要扣头部，**容器侧 MTU 1450 很合理**。

## 5.3 创建后如何验证
在宿主机：
```bash
ip -d link | grep -i vxlan -n
ip -br a | egrep 'vnet10|vxlan|vmbr0|eth0'
```
在 CT 内：
```bash
ip a
ping <同网段另一台 CT>
```
你当时验证 CT100(10.0.10.11) 与 CT101(10.0.10.12) 互 ping 成功。

## 5.4 “创建 VM/CT 时桥接 vmbr0 还是 vmbr1？”
- **如果你要让业务跑在 SDN 的二层网络里**：桥接到 **`vnet10`**（不是 vmbr0）。
- `vmbr0` 通常是宿主对外/私网出口桥。

## 5.5 宿主机出网突然异常（你遇到过）
现象：配置 vnet10 后 `apt update` 报 DNS 解析失败、或某些域名解析异常。
排查顺序：
1) 确认默认路由仍在 vmbr0：
```bash
ip r
```
2) 检查 rp_filter（云上 + 多路由场景经常误杀回包）：
```bash
sysctl net.ipv4.conf.all.rp_filter
```
你后来用的做法是把 rp_filter 放宽：
```bash
cat > /etc/sysctl.d/98-routing.conf <<'EOF'
net.ipv4.conf.all.rp_filter=0
net.ipv4.conf.default.rp_filter=0
net.ipv4.conf.vmbr0.rp_filter=0
net.ipv4.conf.vnet10.rp_filter=0
net.ipv4.ip_forward=1
EOF
sysctl --system
```
3) 检查 DNS：`/etc/resolv.conf`
4) 检查 nftables/iptables 是否误改了 OUTPUT/FORWARD

## 5.6 关于 DHCP
你问过“vnet10 可以用 DHCP 吗？”。
- PVE SDN 可配 DHCP（依赖 dnsmasq/SDN 控制器等），但云上+多节点建议先用静态 IP 把链路跑通。
- 如果要 DHCP：建议后续单独一章规划（避免在安装期引入更多变量）。
