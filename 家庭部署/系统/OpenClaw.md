# OpenClaw

[[家庭系统]] › [[树莓派]] · [打开 AI 网关](http://192.168.50.196:18789/)

树莓派运行 OpenClaw 网关，工作区保存在本机，可访问树莓派的共享目录。具体模型连接由 OpenClaw 自己的配置决定。

## 部署

| 项目 | 配置 |
| --- | --- |
| 主机与入口 | `192.168.50.196:18789`，host 网络 |
| Compose | `/home/zero/openclaw/docker-compose.yml` |
| 镜像 | `openclaw:2026.6.8-npm`，同目录 `Dockerfile.npm-stable` 基于 `openclaw:local` 安装固定 npm 版本 |
| 容器 | `openclaw-openclaw-gateway-1`，重启策略 `unless-stopped` |
| 配置 | `/home/zero/.openclaw` → `/home/node/.openclaw` |
| 工作区 | `/home/zero/.openclaw/workspace` → `/home/node/.openclaw/workspace` |
| 共享盘 | `/home/zero/share` → `/home/node/share`，与 [[Transmission]] 使用同一块外置盘 |

## 维护

恢复时保留原 Compose、环境配置、工作区和镜像构建材料。先在树莓派核对共享盘，再查看项目状态。

```sh
findmnt /home/zero/share
cd /home/zero/openclaw
docker compose ps
```

## 复核

2026-12-14 容器运行中，Mac 访问入口返回 HTTP 200。未验证登录、模型调用或任务执行。
