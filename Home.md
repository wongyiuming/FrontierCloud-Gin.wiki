# FrontierCloud-Gin

本 Wiki 位于独立的 GitHub Wiki 仓库，不加入应用 Git 追踪。

架构为：一个业务主节点 + `only_stroge` 存储节点。存储端采用一个常驻 Go HTTPS 服务；初始化容器完成后退出，不部署 Nginx、Redis、MySQL 或升级器。主节点控制直连/中继及存储额度。存储端使用高位端口，80/443 留给 EVOXT 的预发布主节点 `ml.520mall.cc`。

发布流程为新仓库同源 `dev → main`，CI 限三分钟，重量级验证在开发机完成。系统版本管理仅操作主节点自身。

2026-10-09，生产主节点已迁移至新仓库正式 main `8a6e30975c109d6f59763dbc5f43e33935e71bd6`（PR #1），仍使用 Gin + SQLite。35 张表的全行校验和六份密钥在切换前后完全一致，媒体目录保持原位。开发机最终验证已通过；本轮按维护者授权跳过 EVOXT 预发布验收，未启动其 CD。存储节点由维护者另行部署和加入。

既有主节点已完成交接，不应再用新装命令重置身份、删除关系或清空数据。见 [[发布与迁移|Release-and-Database-Migrations]]。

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
