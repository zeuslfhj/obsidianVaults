# Multica

[[家庭系统]] › [[绿联 NAS]] · [[Mac mini]] · [打开看板](https://multica.local/) · [邮箱登录](https://multica.local/login) · [就绪检查](https://multica.local/readyz)

NAS 保存任务和附件。专用 Mac 账号主动连接看板，领取分配给 Codex 的任务并回传结果。

## 部署

| 项目 | 配置 |
| --- | --- |
| 访问入口 | `https://multica.local`，客户端需信任站点 CA |
| 网络 | [[绿联 NAS]] 共享 Nginx → Unix 套接字 → Multica 内部 Nginx |
| 运行方式 | Compose 项目 `multica`，前端及 API v0.13.0、PostgreSQL 17、内部 Nginx 均不单独发布宿主端口 |
| 维护目录 | `/home/zero/projects/multica` |
| 生效配置 | `/volume1/multica-data/active` |
| 数据库与附件 | `/volume1/multica-data/postgres` 和 `/volume1/multica-data/uploads` |
| 网关文件 | `/volume1/multica-data/edge`，含站点配置、证书和 `socket/api.sock` |

## 执行节点

1. 登录 Mac 的 `multica-runner` 账号。用户级 LaunchAgent 在桌面会话内启动 daemon，使用专用工作区和 Codex CLI。
2. 节点通过 `https://multica.local` 主动接入，执行分配给「Mac mini Codex」的任务。看板可访问和节点可接单需要分别确认。
3. 如果任务停在队列，先在看板核对执行节点是否在线，再检查专用账号的会话、证书信任和模型授权。

## 维护

Mac 源文件位于 `/Users/zero/Projects/personal/deployment/multica/`。`README.md` 说明部署和邮件配置，`activate-nas.sh` 负责管理员激活，`runner.md` 记录执行账号接入，`recovery.md` 记录恢复方法。部署总览在上一级 `Multica部署方案.md`。

数据库、附件和生效配置须来自同一备份批次。已有隔离演练记录，正式实例完整恢复仍待验收。

## 复核

2026-12-14 从 Mac 访问首页、登录页和 `/readyz` 均返回 HTTP 200，证书校验通过。NAS 本机请求会被来源规则拒绝。上一次只读派单成功记录为 2026-12-03，本次未确认节点在线或重新派单。
