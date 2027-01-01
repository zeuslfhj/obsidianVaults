# Home Assistant

[[家庭系统]] › [[树莓派]] · [打开控制台](http://192.168.50.196:8123/) · [设备](http://192.168.50.196:8123/config/devices/dashboard) · [语音助手](http://192.168.50.196:8123/config/voice-assistants)

家庭控制中心负责接收 [[家居终端]] 的状态、执行设备操作，并把 VoiceS3R 的请求交给 [[家庭语音服务]] 和 [[本地语言模型]]。

## 部署

| 项目 | 配置 |
| --- | --- |
| 主机与入口 | 树莓派 `192.168.50.196:8123`，host 网络 |
| 启动方式 | Docker Compose，`/home/zero/homeassistant/compose.yml` |
| 容器与镜像 | `homeassistant` · `ghcr.io/home-assistant/home-assistant:2026.9.4` |
| 运行参数 | `privileged`，自动重启 `unless-stopped`，停止宽限期 60 秒 |
| 配置与数据 | `/home/zero/homeassistant/config` → `/config`，另只读挂载系统时间与 D-Bus |

## 设备地址

[[家居终端|VoiceS3R]] 使用 ESPHome 原生 API，当前端点为 `192.168.50.50:6053`。2027-01-01 原集成自动更新，语音卫星和播放器恢复空闲。新增设备先查 [[华硕路由器#地址分配与绑定|地址分配与绑定]]。详见 [[2027-01-01 VoiceS3R 地址迁移]]。

## 维护

在树莓派上检查当前项目。恢复时保留完整的 `config` 目录，包括集成、凭据和设备注册记录。语音组件使用独立的 Compose 文件。

```sh
cd /home/zero/homeassistant
docker compose ps
```

Mac 上的开发资料位于 `/Users/zero/Projects/personal/homeassistant` 和 `/Users/zero/Projects/personal/codexha`。

## 复核

2026-12-14 容器运行中。Mac 访问控制台、设备页和语音设置页均返回 HTTP 200。树莓派已和 VoiceS3R 建立 ESPHome 连接。

2027-01-01 [[2027-01-01 VoiceS3R 外部观测]] 核对了语音请求和聆听状态，已恢复 Hey Betty，地址及服务配置不变。
