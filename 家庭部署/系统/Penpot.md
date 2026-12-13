# Penpot

[[家庭系统]] › [[绿联 NAS]] · [打开设计工作区](https://penpot.local/) · [检查就绪状态](https://penpot.local/readyz)

团队设计、素材与导出服务。使用 `https://penpot.local/` 访问，客户端需能解析该域名并信任对应的私有 CA。

## 部署

| 项目 | 配置 |
| --- | --- |
| 主机与入口 | NAS `192.168.50.2:443`，Nginx 按域名分流 |
| Compose | 现行项目记录为 `penpot-host`，位于 `/volume1/docker/penpot` |
| 配置文件 | `docker-compose.yml`、`bind.override.yml`、`offline.override.yml` |
| 应用 | Penpot 2.19.3 前端、后端、管理控制台、MCP、导出服务 |
| 基础组件 | 共享 Nginx、PostgreSQL 15、Valkey 8.1 |
| 数据库 | `/home/zero/projects/penpot/postgres` → `/var/lib/postgresql/data` |
| 设计素材 | `/home/zero/projects/penpot/assets` → `/opt/data/assets`，后端可写、前端只读 |

## 维护

1. NAS 管理员先核对现有项目、覆盖文件和宿主机挂载。不要用历史项目 `penpot` 的卷替代现行数据目录。
2. 数据库、素材、实例配置和密钥按同一时间点备份。现有记录中，生产数据的完整恢复演练仍待验收。
3. 如需维护 [[绿联 NAS#共享 HTTPS 入口|共享网关]]，恢复后同时检查 [[Multica]] 的入口。两个应用共用 443，数据库各自独立。

Mac 部署资料位于 `/Users/zero/Projects/personal/deployment/penpot/`。镜像版本和摘要见 `image-lock-amd64.json`，数据绑定见 `bind.override.yml`。

## 复核

2026-12-14 从 Mac 访问首页及 `/readyz` 均返回 HTTP 200，域名解析到 NAS，证书校验通过。本轮未执行登录、设计编辑或导出。
