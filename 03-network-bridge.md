# 03 网络：配置 vmbr0（云上最高风险点）

> 目标：PVE 需要桥 `vmbr0`。云服务器通常单网卡（eth0/ens3）。桥接配置写错会直接断网。

## 3.1 原则
- **只做最小改动**：把原来承载 IP 的物理网卡配置，迁移到 `vmbr0` 上；`eth0` 只做 bridge port。
- **尽量在 VNC 控制台操作**
- 改之前先备份：
```bash
cp -a /etc/network/interfaces /etc/network/interfaces.bak.$(date +%F-%H%M%S)
```

## 3.2 典型 /etc/network/interfaces 模板（静态 IP）
> 按你云上实际 IP/网关改：`address/netmask/gateway`。

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet manual

auto vmbr0
iface vmbr0 inet static
    address <NODE1_LAN_IP>/24
    gateway <LAN_GW_IP>
    bridge-ports eth0
    bridge-stp off
    bridge-fd 0
```

应用：
```bash
ifreload -a
# 或谨慎重启网络（云上不推荐）
```

## 3.3 验证
```bash
ip -br a | egrep 'eth0|vmbr0'
ip r
ping -c 2 <LAN_GW_IP>
```

## 3.4 常见翻车点（你踩过/高频）
1) **改完重启后 Web 不通/SSH 异常**
- 先用外部探测：
  - `nc -vz <ip> 22`
  - `nc -vz <ip> 8006`
- 端口通但 SSH 立刻断：看控制台 sshd 日志。

2) **公网/私网的误解**
- 云厂商公网 IP 往往是 NAT 到私网，宿主机看到的仍是 `172.31.x.x`。
- 所以 vmbr0 通常绑私网 IP；公网访问依赖云的转发策略。

3) **不要额外创建 vmbr1/vmbrX 乱试**
- 你后面问“vmbr1 怎么删”，典型是试错留下的配置。删前确认没有被 SDN/vnet 引用。

## 3.5 回滚策略
如果断网：
- 上 VNC 控制台
- 用备份文件恢复
- `ifreload -a` 或重启
