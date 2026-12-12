# qBittorrent

[[家庭系统|返回家庭系统]] · [打开 qBittorrent Web UI](http://192.168.50.2:8888/)

NAS 上的 BT 下载工具。2026-12-13 NAS 本机 Web UI 返回 HTTP 200，且观察到 `qbittorrent-nox` 进程；其他设备连接待复测。

## 部署

- 绿联 NAS 的 UGOS 应用包 `/volume1/@appstore/com.ugreen.docker.qbittorrent/`，Compose 文件为该目录下的 `docker-compose.yaml`，镜像 `ugreen/qbittorrent:v1`。
- 使用 host 网络，Web UI TCP 8888，BT 端口 6888；重启策略 `always`。相对配置目录 `./config` 映射到 `/config`；下载目录 `/home/zero/software` 映射到 `/downloads`。
- 从 UGOS 应用管理入口维护现有应用；变更或恢复前先备份配置及下载目录，并核对实际挂载和权限。NAS 普通 SSH 账号不能直接访问 Docker，容器级操作需管理员权限。登录凭据不记录在 Wiki。
