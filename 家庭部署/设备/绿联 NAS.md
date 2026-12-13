# 绿联 NAS

[[家庭系统]] › [[家庭网络拓扑.canvas|网络拓扑]] · [打开 UGOS](http://192.168.50.2:9999/)

**DXP4800-Zero** · `192.168.50.2` · 在 Mac 上运行 `ssh ugreen`

NAS 保存设计素材、任务数据、代码仓库和下载文件。Penpot 与 Multica 共用 HTTPS 入口，其余三个应用各有自己的端口。

## 共享 HTTPS 入口

```mermaid
flowchart TB
    A["浏览器或 Mac 执行节点"] -->|HTTPS 443| G["共享 Nginx<br/>192.168.50.2"]
    G -->|penpot.local| P["Penpot 前端"]
    G -->|multica.local| S["Unix 套接字<br/>api.sock"]
    P --> B["Penpot 后端<br/>数据库与素材"]
    S --> M["Multica 内部 Nginx<br/>网页与 API"]
    M --> D["PostgreSQL 17 与附件"]
    classDef edge fill:#dceefb,stroke:#527ca5,color:#16374e
    classDef files fill:#dcf3ee,stroke:#388576,color:#12483e
    class G,S edge
    class B,D files
```

`penpot-mdns.service` 与 `multica-mdns.service` 调用 Avahi 公告站点名。客户端用完整域名访问，网关据此选择证书和站点。Multica 的内部 Nginx 通过 `/volume1/multica-data/edge/socket/api.sock` 接收转发，两个项目各用独立的 Docker 网络。

> [!important] 共享入口的维护范围
> 停止 Penpot 项目的共享 Nginx 会同时中断两个站点。恢复后从局域网客户端检查 [Penpot 就绪状态](https://penpot.local/readyz) 和 [Multica 就绪状态](https://multica.local/readyz)。Multica 拒绝来自 NAS 本机的请求，在 NAS 上收到 403 时应换到局域网客户端复测。

## 服务与数据

| 系统 | 入口 | NAS 上的数据 |
| --- | --- | --- |
| [[Penpot]] | [设计](https://penpot.local/) | `/home/zero/projects/penpot/` 下的 `postgres`、`assets` |
| [[Multica]] | [看板](https://multica.local/) | `/volume1/multica-data/` 下的 `postgres`、`uploads` |
| [[Forgejo]] | [代码](http://192.168.50.2:3000/) | 配置挂载 `/volume1/docker/forgejo-db` |
| [[qBittorrent]] | [下载](http://192.168.50.2:8888/) | `/home/zero/software` |
| [[Firefox]] | [远程浏览器](http://192.168.50.2:5888/) | 下载也写到 `/home/zero/software` |

[[Mac mini]] 上的 `/Volumes/docker` 对应 NAS 的 SMB 共享。[[本地语言模型]] 的 9B 推理在 Mac 上运行。NAS 上的 Qwen4 测试权重已清理，详见 [[2026-12-14 本地模型选型实测]]。

## 复核

2026-12-14 两个域名公告服务均为 `active`。Mac 使用受信 HTTPS 访问两个站点和就绪接口均返回 200。UGOS 的 9999 入口跳转至桌面后返回 200，9443 的自签名证书未通过 Mac 校验。普通 SSH 账号无 Docker 管理权限，变更前由管理员核对实际项目、镜像和挂载。
