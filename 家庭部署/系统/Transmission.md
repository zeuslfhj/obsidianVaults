# Transmission

[[家庭系统]] › [[树莓派]] · [打开下载列表](http://192.168.50.196:9091/transmission/web/)

**文件位置**　树莓派外置盘上的 `/home/zero/share/downloads`。需要直接写到 NAS 时使用 [[qBittorrent]] 或 [[Firefox]]。

## 部署

| 项目 | 配置 |
| --- | --- |
| 主机与端口 | `192.168.50.196`，Web 为 TCP 9091，BT 为 TCP/UDP 51413 |
| Compose | `/home/zero/transmission/compose.yml` |
| 容器 | `transmission`，重启策略 `unless-stopped` |
| 镜像 | `linuxserver/transmission:latest`，2026-12-13 记录的构建为 `4.1.0-r0-ls327` |
| 配置 | `/home/zero/transmission/config` → `/config` |
| 文件 | `/home/zero/share/downloads` → `/downloads` |

## 维护

在树莓派上先确认挂载点。外置盘没有挂载时，同名目录可能落到系统盘。升级或恢复时保留配置、任务数据和文件权限，重新拉取 `latest` 可能改变版本。

```sh
findmnt /home/zero/share
cd /home/zero/transmission
docker compose ps
```

## 复核

2026-12-14 容器运行中，外置盘 `/dev/sda1` 挂载在 `/home/zero/share`。Mac 访问 Web 界面返回 HTTP 200。
