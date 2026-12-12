# Firefox

[[家庭系统|返回家庭系统]] · [打开远程 Firefox](http://192.168.50.2:5888/)

在浏览器内使用 NAS 上的 Firefox，可向 NAS 下载文件。2026-12-13 观察到容器中的 Firefox 进程和 noVNC 页面；其他设备的登录和使用待验证。

## 部署

- 绿联 NAS UGOS 应用包 `/volume1/@appstore/com.ugreen.docker.firefox/`，Compose 配置为该目录下 `docker-compose.yaml`，镜像 `ugreen/firefox:v2`，bridge 网络，重启策略 `always`。
- TCP 5888 映射容器 5800，供浏览器访问；TCP 5999 映射容器 5900。相对目录 `./config` 映射到容器 `/config`，NAS `/home/zero/software` 映射为 `/config/downloads`，与 [[qBittorrent]] 的下载位置相同。
- 使用 UGOS 应用管理入口维护；更改前备份配置和下载目录，并确认权限。配置中含访问凭据，不复制到 Wiki。NAS 普通 SSH 账号不能直接访问 Docker，容器级操作需管理员权限。
