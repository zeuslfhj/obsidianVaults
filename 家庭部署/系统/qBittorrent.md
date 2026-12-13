# qBittorrent

[[家庭系统]] › [[绿联 NAS]] · [打开下载列表](http://192.168.50.2:8888/) · [UGOS 管理](http://192.168.50.2:9999/)

**文件位置**　NAS 的 `/home/zero/software`，与 [[Firefox]] 共用下载目录。要写入树莓派的外置盘，使用 [[Transmission]]。

## 部署

| 项目 | 配置 |
| --- | --- |
| 管理方式 | UGOS 应用管理，底层使用 Docker Compose |
| 应用目录 | `/volume1/@appstore/com.ugreen.docker.qbittorrent/` |
| 配置与镜像 | `docker-compose.yaml` · `ugreen/qbittorrent:v1` |
| 网络与重启 | host 网络，Web UI 为 TCP 8888，BT 端口 6888，自动重启 `always` |
| 应用配置 | 应用目录下 `./config` → `/config` |
| 下载目录 | `/home/zero/software` → `/downloads` |

## 维护

通过 UGOS 管理现有应用。备份时一同保存应用配置、任务记录和下载目录。移动文件后核对任务使用的容器路径 `/downloads` 与实际挂载，避免重复下载。

## 复核

2026-12-14 从 Mac 和树莓派打开 Web UI 均返回 HTTP 200。2026-12-13 NAS 进程检查发现 `qbittorrent-nox`。本次没有添加下载任务。
