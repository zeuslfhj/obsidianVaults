# Forgejo

[[家庭系统]] › [[绿联 NAS]] · [打开代码仓库](http://192.168.50.2:3000/) · [版本接口](http://192.168.50.2:3000/api/v1/version)

家庭 Git 托管服务。浏览器用 3000 端口，Git SSH 用 2222 端口。复制仓库页面上的克隆地址即可连接相应仓库。

## 部署

| 项目 | 配置 |
| --- | --- |
| Compose | `/volume1/docker/forgejo-db/docker-compose.yaml` |
| 镜像 | `codeberg.org/forgejo/forgejo:15` |
| 端口映射 | NAS `3000` → 容器 `3000`，NAS `2222` → 容器 `22` |
| 持久目录 | `/volume1/docker/forgejo-db` → `/data` |

## 维护

备份当前数据和 Compose 配置。管理员操作前先核对运行容器的实际挂载和镜像，避免误用 `/home/zero/projects/dockers/ugreen-forgejo/` 的旧版 10 配置。该旧副本使用 3001，与现行入口不同。

## 复核

2026-12-14 从 Mac 访问首页返回 HTTP 200。2026-12-13 NAS 本机版本接口返回 `15.0.1+gitea-1.22.0`，与版本 15 的配置对应。当前账号无法通过 NAS Docker 接口核对运行时挂载。
