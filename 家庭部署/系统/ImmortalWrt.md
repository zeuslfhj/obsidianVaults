# ImmortalWrt

[[家庭系统|返回家庭系统]] · [打开 ImmortalWrt](http://192.168.50.4/)

树莓派上的容器化路由系统。2026-12-13 容器运行，NAS 访问该地址返回 HTTP 200。

## 部署

- Compose 文件 `/home/zero/immortalwrt/immortalwrt-rpi/docker-compose.yml`，镜像 `immortalwrt:rpi-armv8`，由同目录 Dockerfile 和 rootfs 构建；容器 `immortalwrt` 以 privileged 模式运行并自动重启。
- 使用 `eth0` 上的 macvlan 网络，容器独立地址 `192.168.50.4`，网络网关 `192.168.50.1`。macvlan 可能使宿主树莓派无法直接访问容器；应从其他局域网设备验证。
- 检查：`ssh raspberry`，然后 `cd /home/zero/immortalwrt/immortalwrt-rpi && docker compose ps`。运行容器未发现外部数据挂载，重建前须先核实并备份容器内配置，避免丢失网络设置。
