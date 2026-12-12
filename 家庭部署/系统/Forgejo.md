# Forgejo

[[家庭系统|返回家庭系统]] · [打开 Forgejo](http://192.168.50.2:3000/)

家庭 Git 仓库服务。2026-12-13 NAS 本机版本接口返回 `15.0.1+gitea-1.22.0`。

## 部署

- NAS `192.168.50.2`，在 `/volume1/docker/forgejo-db/docker-compose.yaml` 发现 Forgejo Compose 配置，镜像 `codeberg.org/forgejo/forgejo:15`，Web 映射 `3000:3000`，Git SSH 映射 `2222:22`。
- 配置中 `/volume1/docker/forgejo-db` 映射到容器 `/data`，应连同部署配置一起保护和备份。
- `/home/zero/projects/dockers/ugreen-forgejo/` 另有旧的版本 10 配置及不同端口；当前 3000 和版本 API 与版本 15 配置相符，但因 NAS Docker 权限不足，尚未核对运行容器及其实际挂载。管理员维护前须确认真实 Compose 项目及数据，不要直接运行旧配置。
- Git SSH 使用 NAS 的 2222 端口，具体仓库地址以 Forgejo 页面提供的克隆链接为准。
