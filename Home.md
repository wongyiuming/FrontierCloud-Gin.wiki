# FrontierCloud 使用指南

本文跟随已合并源码维护；各节点实际运行版本以 `foc status` 为准。

一个 Master 管理业务，Direct / Relay 提供存储和备份资源。普通媒体加解密在浏览器完成。
服务使用 Go、原生 HTML/CSS/JavaScript，默认 SQLite，可选 MySQL 业务库。

- [[安装与配置|Deployment-and-Configuration]]
- [[日常 foc 升级|Operator-Upgrades]]
- [[节点与迁移|Cluster-and-Resource-Model]]
- [[媒体、封面与缓存|Media-and-Storage]]
- [[连续播放|Playback-Continuity]]
- [[排障与证书|Operations-and-Troubleshooting]]
- [[命令参考|Command-Reference]]
- [[发布与数据库|Release-and-Database-Migrations]]
- [[工程与验收|Engineering-and-CI]] · [[镜像发布|Runtime-Image-Delivery]]
- [[临时预发布|Staging-CD]] · [[架构|Architecture]]

Updater、Admin 在线升级、外部 CD、Compute Worker 和格式转换已移除。语音控制尚未实现。
默认安装与旧发布入口清理已合并于 [PR #31](https://github.com/wongyiuming/FrontierCloud-Gin/pull/31)。
历史版本和验收见 [[历史索引|Historical-Index]]，不作为当前操作步骤。
