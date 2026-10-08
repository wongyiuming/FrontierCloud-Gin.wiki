# FrontierCloud-Gin

本 Wiki 位于独立的 GitHub Wiki 仓库，不加入应用 Git 追踪。

架构正在升级为：一个业务主节点 + `only_stroge` 存储节点。存储端采用一个常驻 Go HTTPS 服务；初始化容器完成后退出，不部署 Nginx、Redis、MySQL 或升级器。主节点控制直连/中继及存储额度。存储端使用高位端口，80/443 留给 EVOXT 的预发布主节点 `ml.520mall.cc`。

发布流程为新仓库同源 `dev → main`，CI 限三分钟，重量级验证在开发机完成。系统版本管理仅操作主节点自身。

当前更改尚未完成发布验证。请勿按新装流程重置现有身份、删除节点关系或清空数据；完整无损交接指导须随验证后的版本发布。

## 导航

- [[部署与配置|Deployment-and-Configuration]]
- [[架构|Architecture]]
- [[节点与资源|Cluster-and-Resource-Model]]
- [[媒体与冷备份|Media-and-Storage]]
- [[播放连续性|Playback-Continuity]]
- [[运维排障|Operations-and-Troubleshooting]]
- [[工程与三分钟 CI|Engineering-and-CI]]
- [[发布与迁移|Release-and-Database-Migrations]]
- [[EVOXT 预发布 CD|Staging-CD]]
- [[命令参考|Command-Reference]]
- [[验证证据|Audit-and-Validation]]
- [[目录改名恢复与车机首屏诊断|Rename-Recovery-and-First-Load]]
