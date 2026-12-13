# ImmortalWrt

[[家庭系统]] › [[树莓派]] · [打开管理页](http://192.168.50.4/)

树莓派上的路由系统容器，通过 macvlan 在家庭网段内获得独立地址 `192.168.50.4`。访问它时直接使用这个地址，无需在树莓派地址后加端口。

## 部署

| 项目 | 配置 |
| --- | --- |
| Compose | `/home/zero/immortalwrt/immortalwrt-rpi/docker-compose.yml` |
| 构建方式 | 同目录 Dockerfile 和 ARMv8 rootfs 构建 `immortalwrt:rpi-armv8` |
| 运行方式 | 容器 `immortalwrt`，`privileged`，`/sbin/init`，重启策略 `unless-stopped` |
| 网络 | 父接口 `eth0`，macvlan，`192.168.50.0/24` |
| 默认网关 | [[华硕路由器]] `192.168.50.1` |

## 维护

运行容器未见外部数据挂载。重建前先导出并核实容器内路由配置。检查时在树莓派运行以下命令。

```sh
cd /home/zero/immortalwrt/immortalwrt-rpi
docker compose ps
docker exec immortalwrt ip route show default
```

macvlan 下宿主机可能不能直接访问自身容器，优先在 Mac 或 NAS 上复测管理页。

## 复核

2026-12-14 Mac 与 NAS 访问管理页均返回 HTTP 200。三台主机和容器自身的默认路由都指向 `.1`。其他终端是否单独选用 `.4` 尚未核实。
