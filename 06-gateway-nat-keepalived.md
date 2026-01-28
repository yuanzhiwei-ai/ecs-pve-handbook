# 06 出口与漂移网关：keepalived + nftables（公网访问内网 CT）

> 目标：让 `10.0.10.0/24` 的 CT 出网；并且网关 IP `10.0.10.1` 在三节点间漂移（容灾）。同时支持从公网访问某个 CT 端口（DNAT）。

## 6.1 核心思路（你最终跑通的方式）
- `vnet10` 是二层网；CT 默认网关指向 `10.0.10.1`
- `10.0.10.1` 由 keepalived 在三节点漂移（谁是 MASTER 谁就持有该 IP）
- MASTER 节点用 nftables 做：
  - SNAT：`10.0.10.0/24` → `vmbr0` 出口（masquerade）
  - （可选）DNAT：公网:端口 → CT:端口

## 6.2 让宿主具备转发能力
```bash
sysctl -w net.ipv4.ip_forward=1
cat > /etc/sysctl.d/99-ipforward.conf <<'EOF'
net.ipv4.ip_forward=1
EOF
sysctl --system
```

## 6.3 nftables：最小可用 NAT（你当时的配置）
`/etc/nftables.conf`：
```nft
flush ruleset

table inet nat {
  chain postrouting {
    type nat hook postrouting priority 100;
    oifname "vmbr0" ip saddr 10.0.10.0/24 masquerade
  }
}

table inet filter {
  chain forward {
    type filter hook forward priority 0;
    ct state established,related accept
    iifname "vnet10" oifname "vmbr0" accept
  }
}
```
启用：
```bash
apt -y install nftables
systemctl enable --now nftables
nft list ruleset
```

## 6.4 keepalived：漂移网关 IP
你遇到过关键报错：
```text
bind unicast_src 10.0.10.2 failed 99 - Cannot assign requested address
(VNET10_GW): entering FAULT state
```
原因：keepalived 配置的 `unicast_src_ip` **必须是本机真实存在的地址**。

推荐写法：
- 每台节点在 `vnet10` 上配置一个“本机固定 IP”（例如：
  - 01: `10.0.10.2`
  - 02: `10.0.10.3`
  - 03: `10.0.10.4`
- VIP（漂移 IP）为：`10.0.10.1`

并确保 `vnet10` 启动时能带上该本机 IP（否则 reboot 后你会遇到“vnet10 没 IP，VIP 漂不过来”）。

> 经验：对 SDN 生成的接口，**别靠手工 `ip addr add` 临时加**，要把它做成可持久化（通过 SDN 配置/ifup hooks/systemd unit）。

## 6.5 公网访问内网 CT（DNAT 例子）
假设：
- 公网 `<PUBLIC_IP>` NAT 到私网 `<NODE1_LAN_IP>`（PVE 宿主 vmbr0）
- 想暴露 CT100 的 SSH：`10.0.10.11:22`
- 对外端口用 2222

nftables 增加（示意）：
```nft
table inet nat {
  chain prerouting {
    type nat hook prerouting priority -100;
    iifname "vmbr0" tcp dport 2222 dnat to 10.0.10.11:22
  }
}

table inet filter {
  chain forward {
    type filter hook forward priority 0;
    ct state established,related accept
    iifname "vmbr0" oifname "vnet10" tcp dport 22 accept
    iifname "vnet10" oifname "vmbr0" accept
  }
}
```

然后你在本地连接：
```bash
ssh -p 2222 root@<PUBLIC_IP>
```

你还遇到过：`Too many authentication failures`。
- 这是本地 SSH agent/密钥尝试太多导致服务器断开。
- 解决：
```bash
ssh -p 2222 -o IdentitiesOnly=yes root@<PUBLIC_IP>
```
或者指定 `-i` 使用单一私钥。

## 6.6 CT 里密码不对？
你最后在 CT 内通过：
```bash
passwd root
systemctl restart ssh
```
解决了登录问题。
注意：模板/创建时填的密码不一定等于最终 root 密码（取决于模板、cloud-init、PVE 创建方式）。
