# Home Assistant

[[家庭系统|返回家庭系统]] · [打开 Home Assistant](http://192.168.50.196:8123/)

## 用途与状态

家庭设备控制与 Assist 语音入口。2026-12-13 树莓派 Docker 显示容器运行中，NAS 访问首页返回 HTTP 200。Core 镜像为 `ghcr.io/home-assistant/home-assistant:2026.9.4`。

## 部署

- 主机：树莓派 `192.168.50.196`，Docker Compose；文件 `/home/zero/homeassistant/compose.yml`。
- 容器 `homeassistant` 使用 host 网络，监听 TCP 8123，`unless-stopped` 自动重启。配置目录 `/home/zero/homeassistant/config` 映射为容器 `/config`；还挂载本机时间和 D-Bus。
- 登录树莓派后检查：`cd /home/zero/homeassistant && docker compose ps`。恢复部署应保留完整配置目录与原 Compose 文件，并核对设备、网络及凭据；语音依赖见 [[家庭语音服务]] 和 [[本地语言模型]]。
- Mac 上相关配置与开发记录：`/Users/zero/Projects/personal/homeassistant`、`/Users/zero/Projects/personal/codexha`。
