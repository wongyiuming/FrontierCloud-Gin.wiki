# v1.0.0 架构概览

| 组件 | 职责 |
| --- | --- |
| 浏览器 | 原生 HTML、CSS、JavaScript 界面，媒体播放与分块 AES-GCM 加解密。目录页按需解析封面。 |
| 主站 | Go 和 Gin 处理业务。Master 用 SQLite 管理目录、账户、歌词关系、权限和对象归属。Redis 提供运行时支持。 |
| Nginx | 主站公网入口。内置 Nginx 和 Web 通过项目内专用 Unix 套接字通信。重建后无需维护容器 IP 白名单。 |
| 存储 | 保存所属对象、处理授权读取和配额。Direct 允许获授权的浏览器直读，Relay 由 Master 转发。 |
| certificate-agent | 自动签发、发布、续期和检查证书。 |
| host-port-monitor | 通过宿主网络和 NET_ADMIN 观察端口、执行主机级 IP 策略。部署前核对[主机要求](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/protocol/v2/native-deployment.md#host-requirements)。 |

一个业务集群只有一个 Master。备份用于恢复，系统不支持多主或自动接管。不要绕开业务事务直接修改媒体路径、对象归属和数据表。历史字段 `Follower` 和 `only_stroge` 仍有持久化兼容用途。

按 [v1.0.0 安装命令](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/README.md) 从 GHCR 拉取已发布的 Web 和 Nginx 镜像。无需安装全局宿主机管理工具。详见[架构约束](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/ARCHITECTURE.md)和[当前能力](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/current-capabilities.md)。