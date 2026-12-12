# Penpot

[[家庭系统|返回家庭系统]] · [打开 Penpot](https://penpot.local/)

设计与协作平台。域名由 NAS 在局域网公告，访问设备需信任对应私有 CA。2026-12-13 NAS 本机以域名请求返回 HTTP 200；其他设备需实测。

## 部署

- 绿联 NAS `192.168.50.2`，Docker Compose；配置目录 `/volume1/docker/penpot`，应用镜像版本 `2.19.3`。
- Nginx 网关发布 NAS 的 TCP 443，按域名同时转发 Penpot 和 [[Multica]]；前端、后端、PostgreSQL、Valkey 等在内部网络。服务详情与镜像锁见 Mac 上 `/Users/zero/Projects/personal/deployment/penpot/docker-compose.yml` 和 `image-lock-amd64.json`。
- PostgreSQL 数据在 `/home/zero/projects/penpot/postgres`，素材在 `/home/zero/projects/penpot/assets`；数据库、素材、配置和密钥应作为同一恢复点备份。
- NAS 普通 SSH 用户无 Docker socket 权限。管理员维护时先核对实际 Compose 文件、覆盖配置及挂载，不要仅凭仓库副本重建共享网关。操作和备份资料在 Mac 的 `/Users/zero/Projects/personal/deployment/penpot/`；正式备份恢复演练仍有待完成。网关维护后复测 Penpot 和 Multica。
