# Mac mini

[[家庭系统]] › [[家庭网络拓扑.canvas|网络拓扑]] · [本机模型状态](http://127.0.0.1:8000/health) · [本机语音合成状态](http://127.0.0.1:10451/health)

**Apple M4 · 32 GB 统一内存**　`en0` 使用 `192.168.50.197`，`en1` 同时有 `192.168.50.214`。本次连接树莓派使用 `.197`，默认出口是 `en0`。

## 这台机器运行什么

| 工作 | 运行位置 | 谁在使用 |
| --- | --- | --- |
| [[本地语言模型]] | oMLX 加载 Qwen3.5 9B，模型在 Mac 本地 | 树莓派上的 Home Assistant 通过兼容接口请求 |
| [[家庭语音服务]] | SenseVoice、Fun-ASR-Nano、Qwen3-TTS，必要时使用联网的 Edge | VoiceS3R 经 Home Assistant 接入 |
| [[Multica]] 执行节点 | `multica-runner` 账号的 daemon 和 Codex CLI | NAS 看板分派任务，Mac 领取并回传 |
| [[绿联 NAS]] 共享 | SMB 共享 `docker` 挂载于 `/Volumes/docker` | Mac 访问 NAS 文件 |

## 连接方向

```mermaid
flowchart TB
    M["Mac mini · .197"] -->|SSH 22 建立反向隧道| P["树莓派 · .196"]
    P -->|经隧道请求推理| A["Mac 本机模型服务"]
    M -->|HTTPS 443 领取任务| N["NAS · multica.local"]
    M -->|SMB 读取共享| S["NAS · docker 共享"]
    classDef mac fill:#eee8fc,stroke:#8063ba,color:#462d71
    classDef nas fill:#dcf3ee,stroke:#388576,color:#12483e
    classDef pi fill:#fff0d7,stroke:#bf862f,color:#674410
    class M,A mac
    class S,N nas
    class P pi
```

Mac 发起 SSH 连接后，树莓派只需访问自己的 `127.0.0.1` 就可以使用 Mac 的模型。[[家庭语音服务#隧道端口|隧道端口表]] 列出了两端的对应关系。离开 Mac 点开本页的本机链接时，浏览器会访问当前设备。

## 维护位置

- 当前用户的服务定义在 `~/Library/LaunchAgents/`。oMLX 用 `sh.brew.omlx`，语音服务和隧道用 `com.codexha.voices3r-` 前缀。
- 部署资料在 `/Users/zero/Projects/personal/deployment/`，语音代码和验收记录在 `/Users/zero/Projects/personal/codexha/`。
- Mac 离线时，NAS 看板和树莓派控制台可以独立提供网页。依赖 Mac 的新任务、语音识别、问答和合成会受到影响。

## 复核

2026-12-14 oMLX 报告一个模型已加载，语音合成健康接口报告 `ready`。SMB 挂载目录存在。执行节点是否在线需看 Multica 中的运行状态。2026-12-13 盘点时 Mac 的 Docker Desktop 引擎未运行，上述模型由 macOS 用户服务管理。
