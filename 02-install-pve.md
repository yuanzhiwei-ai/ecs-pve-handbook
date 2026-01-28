# 02 安装 PVE（Debian 12 → Proxmox VE 8）

> 本节按“云上最稳”的方式写：不换内核不乱改网络，先把 PVE 装起来并能登录 Web。

## 2.1 更新系统与基础包
```bash
apt update
apt -y upgrade
apt -y install curl ca-certificates gnupg lsb-release
```

## 2.2 配置 Proxmox 软件源（避坑：禁用 enterprise）
1) 导入 Proxmox key（按官方方式；不同版本 keyring 路径可能变化）：
```bash
wget -qO /usr/share/keyrings/proxmox-release-bookworm.gpg \
  https://enterprise.proxmox.com/debian/proxmox-release-bookworm.gpg
```

2) 配置 no-subscription 源：
```bash
cat > /etc/apt/sources.list.d/pve-no-subscription.list <<'EOF'
deb [signed-by=/usr/share/keyrings/proxmox-release-bookworm.gpg] http://download.proxmox.com/debian/pve bookworm pve-no-subscription
EOF
```

3) **禁用** enterprise 源（你遇到过 401 Unauthorized，导致 apt 直接失败）：
```bash
sed -i 's/^deb/# deb/g' /etc/apt/sources.list.d/pve-enterprise.list 2>/dev/null || true
sed -i 's/^deb/# deb/g' /etc/apt/sources.list.d/ceph.list 2>/dev/null || true
```

> 你踩过的坑：
> - `apt update` 报 401 + “not signed”
> - 手工加 no-subscription 后又报 `Signed-By` 冲突
>
> 处理原则：**同一个源只保留一种 signed-by 写法**，不要同时存在旧的与新的。遇到冲突时：
> - `grep -R "download.proxmox.com/debian/pve" -n /etc/apt/sources.list /etc/apt/sources.list.d/*`
> - 确保只剩一个条目，且 signed-by 指向同一个 keyring。

4) 更新：
```bash
apt update
```

## 2.3 安装 PVE
你当时问过这条命令是否正确：
```bash
apt -y install proxmox-ve postfix open-iscsi
```
- `postfix`：用于系统邮件告警（可选；没需求就选 Local only）
- `open-iscsi`：可选（后续若用 iSCSI 存储再装也行）

安装完成后：
```bash
systemctl status pveproxy
ss -lntp | grep 8006
```

## 2.4 设置 root 密码（非常关键）
你之前因为“没设置 root 密码”导致 Web 登录与 SSH 行为异常。
```bash
passwd root
```

## 2.5 访问 Web UI
- 访问：`https://<你的IP>:8006`
- 用户：`root`
- 密码：刚设置的 root 密码

如果浏览器打不开，但 `nc -vz <ip> 8006` 显示 succeeded：
- 多半是安全组/防火墙/浏览器证书/HTTPS 代理问题。

## 2.6 （可选）重启与引导项风险提示
你曾经在 `update-grub` + reboot 后出现“机器像起不来/SSH 被断开”。云上装 PVE 改内核/引导要谨慎：
- 尽量确认 VNC 可用
- 重启前确认网桥配置未改坏
- 重启后如果 8006/22 端口通但 SSH 握手被立刻断开（`kex_exchange_identification: Connection closed`）：
  - 可能是 sshd 不起来/hosts.deny/Fail2ban/安全策略
  - 优先上控制台查看 `systemctl status ssh`、`journalctl -xe`
