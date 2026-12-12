# Multica

[[家庭系统|返回家庭系统]] · [打开 Multica](https://multica.local/) · [登录](https://multica.local/login)

任务看板运行在 NAS，Mac mini 的专用账号运行 daemon 和 Codex 执行任务。2026-12-03 的实施记录显示 Mac 页面和只读测试任务已通过；2026-12-13 从 NAS 本机请求为 403，符合网关拒绝 NAS 来源的规则，不能据此判断局域网客户端健康。

## 部署

- NAS `192.168.50.2`，Docker Compose 项目包含前端、后端、PostgreSQL 17 和内部 Nginx，应用版本 v0.13.0；通过 [[Penpot]] 共享网关 443 和专用 Unix socket 按域名转发，Multica 容器不直接发布宿主机端口。
- 项目 `/home/zero/projects/multica`；实际生效配置 `/volume1/multica-data/active`；数据库 `/volume1/multica-data/postgres`，附件 `/volume1/multica-data/uploads`，网关配置及 socket 在 `/volume1/multica-data/edge`。NAS Avahi 发布域名，客户端需信任对应 CA。
- Mac mini 使用 `multica-runner` 账号及 LaunchAgent 管理的 daemon，主动连接同一 HTTPS 入口；该账号登录后才有对应后台会话。登录使用邮件验证码，真实 SMTP 凭据保存在 NAS。
- 部署与维护入口：Mac `/Users/zero/Projects/personal/deployment/multica/README.md`、`runner.md`、`recovery.md`，以及 `/Users/zero/Projects/personal/deployment/Multica部署方案.md`。需 NAS 管理员权限；备份数据库、附件和配置须使用同一恢复点。正式实例的完整备份与恢复验收仍待完成。
