# Firefox

[[家庭系统]] › [[绿联 NAS]] · [打开远程浏览器](http://192.168.50.2:5888/) · [UGOS 管理](http://192.168.50.2:9999/)

**文件位置**　通过 noVNC 使用 NAS 上的 Firefox，下载文件保存在 NAS 的 `/home/zero/software`。[[qBittorrent]] 也写入这个目录。

## 部署

| 项目 | 配置 |
| --- | --- |
| 管理方式 | UGOS 应用管理，底层使用 Docker Compose |
| 应用目录 | `/volume1/@appstore/com.ugreen.docker.firefox/` |
| 配置与镜像 | `docker-compose.yaml` · `ugreen/firefox:v2` |
| 网络与重启 | bridge 网络，自动重启 `always` |
| 端口映射 | 浏览器 `5888 → 5800`，VNC `5999 → 5900` |
| 浏览器配置 | 应用目录下 `./config` → `/config` |
| 下载目录 | `/home/zero/software` → `/config/downloads` |

## 维护

通过 UGOS 管理应用。浏览器配置和下载目录分别备份。应用配置包含登录信息，只在 NAS 上维护。排查下载位置时检查远程浏览器的保存路径。

## 复核

2026-12-14 从 Mac 和树莓派访问 noVNC 入口均返回 HTTP 200。2026-12-13 确认 Firefox 进程位于 Docker 容器内。本次未进入远程桌面。
