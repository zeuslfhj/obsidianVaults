# Transmission

[[家庭系统|返回家庭系统]] · [打开 Transmission](http://192.168.50.196:9091/transmission/web/)

树莓派上的下载工具。2026-12-13 容器运行中，NAS 访问 Web UI 返回 HTTP 200。

## 部署

- 主机树莓派 `192.168.50.196`；Docker Compose 文件 `/home/zero/transmission/compose.yml`，镜像 `linuxserver/transmission:latest`，运行容器记录版本 `4.1.0-r0-ls327`；`unless-stopped` 自动重启。
- Web UI TCP 9091；BT 端口 TCP/UDP 51413。`/home/zero/transmission/config` 映射为 `/config`，下载目录 `/home/zero/share/downloads` 映射为 `/downloads`；`/home/zero/share` 当前为外置盘挂载点。
- 检查：`ssh raspberry`，然后 `cd /home/zero/transmission && docker compose ps`。恢复或重启前确认外置盘已经挂载，保留配置、下载数据和文件权限。`latest` 标签可能随重新拉取改变版本。
