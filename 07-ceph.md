# 07 Ceph：三节点 + 多盘（RBD & CephFS）

> 目标：用 Ceph 做共享存储。示例状态：3 MON + 1 active MGR + 24 OSD，HEALTH_OK。

## 7.1 先说结论：LXC rootfs 推荐 RBD
你踩到的坑：
- CephFS Storage 在 PVE 里默认只支持 `backup, iso, vztmpl`，不支持 `rootdir`
- 你执行：
  - `pvesm set cephfs --content rootdir,...` → 报 `storage does not support content type 'rootdir'`

因此：
- **CT/VM 磁盘（rootfs/images）**：用 **RBD**
- **共享目录、备份、模板、ISO**：用 **CephFS**（或 NFS 等）

## 7.2 健康检查
```bash
ceph -s
ceph osd stat
ceph health detail | head -n 50
```
你的示例输出显示 `HEALTH_OK`，OSD 全 up/in，属于正常。

## 7.3 副本数 size / min_size
常见问题：：
- pool size = 3
- min_size = 2

三节点最常见：
- `size=3`：三副本
- `min_size=2`：允许丢 1 副本仍可写

查看与设置：
```bash
ceph osd pool get <pool> size
ceph osd pool get <pool> min_size
# 示例（谨慎执行）
# ceph osd pool set <pool> size 3
# ceph osd pool set <pool> min_size 2
```

## 7.4 RBD pool 与 PVE Storage
确认 rbd pool 存在：
```bash
ceph osd pool ls
ceph osd pool ls detail | grep -A3 -w rbd
```
你启用了 autoscale：
```bash
ceph osd pool set rbd pg_autoscale_mode on
```

在 PVE 添加 RBD Storage（你用的命令）：
```bash
pvesm add rbd rbd-storage --pool rbd --content rootdir,images --krbd 0
```
验证：
```bash
pvesm status
```
注意：你曾误执行 `pvesm list rbd`，报 `storage 'rbd' does not exist`，因为 storage 名叫 `rbd-storage`。

## 7.5 CephFS（用于共享目录/模板/备份）
你配置片段：
```ini
cephfs: cephfs
  path /mnt/pve/cephfs
  content backup,iso,vztmpl
  fs-name cephfs
```

## 7.6 CephFS 漂移/容灾如何验证
常见问题：“怎么测 CephFS Storage 漂移”。思路：
- Ceph 本身是分布式，PVE 节点挂载的 cephfs 只要集群健康就都可用。
- 验证点：
  1) 在三节点都能看到同一目录结构
  2) 写入/读取一致
  3) 人为停止某节点 MON/OSD 后，`ceph -s` 是否仍 HEALTH_OK/降级但可用

命令：
```bash
ceph fs status
mount | grep ceph
```
