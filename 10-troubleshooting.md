# 10 常见故障速查（按你踩坑优先级排序）

## 10.1 Web(8006) 不通 / SSH(22) 行为异常
### 症状 A：`nc -vz <ip> 8006` 成功，但浏览器打不开
- 检查：安全组/云防火墙/本地网络/浏览器证书/代理

### 症状 B：22 端口通，但 SSH 一连就断
你日志：`kex_exchange_identification: Connection closed by remote host`
- 上云控制台看：
```bash
systemctl status ssh
journalctl -u ssh --since "30 min ago" --no-pager | tail -n 200
```

## 10.2 apt / pveam 报 `Temporary failure resolving ...`
这在你记录里出现非常多次。
排查顺序：
1) 能否 ping 外网 IP：
```bash
ping -c 2 223.5.5.5
```
2) DNS 是否可用：
```bash
getent hosts deb.debian.org
cat /etc/resolv.conf
```
3) 默认路由是否正确（仍走 vmbr0）：
```bash
ip r
```
4) rp_filter 是否误杀（多网段/overlay 典型问题）：
```bash
sysctl net.ipv4.conf.all.rp_filter
```
如需放宽（你用过）：见 05-sdn-vxlan.md 的 sysctl。

## 10.3 enterprise 源 401 / apt “not signed”
你遇到：
- `https://enterprise.proxmox.com/... 401 Unauthorized`
解决：注释 enterprise 源，只保留 no-subscription。

## 10.4 `Signed-By` 冲突
你遇到：
```text
Conflicting values set for option Signed-By regarding source http://download.proxmox.com/debian/pve/
```
解决：
- 搜索所有 proxmox 源定义，只保留一份。
```bash
grep -R "download.proxmox.com/debian/pve" -n /etc/apt/sources.list /etc/apt/sources.list.d/*
```

## 10.5 keepalived 进入 FAULT（unicast_src 绑定失败）
你遇到：
- `bind unicast_src 10.0.10.2 failed ... Cannot assign requested address`
解决：
- `unicast_src_ip` 必须是本机已经配置在接口上的 IP
- reboot 后要保证 `vnet10` 上的本机 IP 持久存在

## 10.6 CephFS 不能放 CT rootfs
你遇到：
- `storage does not support content type 'rootdir'`
解决：
- 用 RBD Storage 存 CT rootfs：`pvesm add rbd ... --content rootdir,images`

## 10.7 `pvesm config` 命令不存在
你遇到：
- `pvesm config` → unknown command
正确方式：
- 直接看 `/etc/pve/storage.cfg`
- 或用 `pvesm status / pvesm list <storage>`

## 10.8 本地 ssh 报 Too many authentication failures
解决：
```bash
ssh -o IdentitiesOnly=yes -p 2222 root@<ip>
```
或显式指定 `-i`。
