# 01 安装前检查（强烈建议逐条确认）

## 1.1 机器与系统前提
- 3 台 ECS（建议同型号/同 CPU 代际）
- 每台：系统盘 + 8 块数据盘（用于 Ceph OSD）
- 建议 OS：Debian 12 (bookworm)
- 需要 root 权限（至少能 sudo）

> 你之前遇到过：没设 root 密码导致 Web/SSH 过程混乱。建议明确 root 口令与 SSH 方式。

## 1.2 网络与访问前提
- 每台机器至少有：
  - 私网 IP（例：`<NODE1_LAN_IP>/24`）
  - 公网 IP（例：`<PUBLIC_IP>`）但通常是云厂商 NAT 到私网
- 确认云防火墙/安全组放通：
  - 22/tcp（SSH）
  - 8006/tcp（PVE Web）
  - 集群 corosync：5405/udp（以及按实际配置）
  - VXLAN：4789/udp（如果用 VXLAN）
  - Ceph：
    - MON 3300/tcp, 6789/tcp
    - OSD 6800-7300/tcp（范围视版本）

## 1.3 事前“救命”准备
- **强烈建议**在云厂商控制台开启/确认 VNC/串口控制台可用（改网络时防止断连）。
- 记录当前网卡配置：
  - `ip -br a`
  - `ip r`
  - `/etc/network/interfaces`（或 NetworkManager 配置）

## 1.4 DNS/出网健康检查（先把底座打稳）
在每台节点执行：
```bash
ip -br a
ip r
ping -c 2 223.5.5.5
getent hosts deb.debian.org
cat /etc/resolv.conf
```

- 如果 `ping 223.5.5.5` OK 但 `apt update` 报 `Temporary failure resolving`：
  - 90% 是 DNS 配置/被覆盖/被 SDN 或 rp_filter 影响。

> 你的记录里出现过：
> - `mirrors.ivolces.com` 在某些 DNS 解析为 NXDOMAIN
> - 宿主机能解析 IPv6 但 apt 仍失败
> 建议：优先用**可控的 DNS**（例如云内 DNS、223.5.5.5、8.8.8.8），并确认没有被 systemd-resolved/网络脚本覆盖。

## 1.5 时间同步（集群/ceph 都怕时间漂）
```bash
timedatectl status
```
- 建议启用 chrony/systemd-timesyncd。
