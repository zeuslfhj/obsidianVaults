# OpenClaw

[[家庭系统|返回家庭系统]] · [打开 OpenClaw 网关](http://192.168.50.196:18789/)

树莓派上的 AI 网关。2026-12-13 Docker 容器运行，树莓派本机访问首页返回 HTTP 200；其他设备和登录流程待验证。

## 部署

- 树莓派 `192.168.50.196`，Docker Compose `/home/zero/openclaw/docker-compose.yml`，镜像 `openclaw:2026.6.8-npm`，容器 `openclaw-openclaw-gateway-1` 使用 host 网络，监听 TCP 18789。
- 持久目录 `/home/zero/.openclaw`，工作区 `/home/zero/.openclaw/workspace`，另挂载 `/home/zero/share`。实际配置和密钥保存在主机上。
- 检查：`ssh raspberry`，然后 `cd /home/zero/openclaw && docker compose ps`。恢复前保留 Compose、环境配置、工作区和相关挂载，确认模型和账号依赖。
