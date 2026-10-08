# 发布与数据库迁移

新仓库仅 `dev` / `main`；同仓库 `dev → main` PR 经精确源提交 CI、开发机验收和审查后发布。合并后 fast-forward dev；不 force-push。旧 FrontierCloud 仓库不改名、不改写。

2026-10-08 本次迁移按维护者授权跳过预发布；不省略开发机验证、PR 审查
和合并。生产使用开发机从最终 main SHA 编译的不可变镜像，不在生产机编译。
保留原数据库、媒体、身份、密钥及 Redis/STUN，维护窗口只备份数据库；
媒体由维护者另行备份。冻结数据库逐表逐字段验证，发现差异即停止放行。

版本管理只管理主节点自己，存储端没有升级器或同步流程。最多显示十个近期发布 PR 的标题、说明和日期。历史列表不是部署授权；选择回退版本仍须精确树、分支、最新源 CI 和祖先关系校验。代码回退不回退数据库。

SQLite 停写关连接后完整离线备份，或使用 SQLite backup API / VACUUM INTO；不能只热拷贝 WAL 模式的 .db。MySQL 用一致性逻辑导出，避免并发 DDL，不热拷贝数据目录。

业务 SQL 冷备份是恢复工件，存储端以文件保存，不运行数据库容器。它不包含全部身份密钥、关系、日志和媒体；完整灾备必须单独保存这些内容。

既有盘不能靠删除主节点关系、重建身份后重新配对恢复。必须保留稳定 ID 与所有权并完成验证过的交接。[主节点版本管理](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/master-self-release.md)；[存储迁移安全](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/storage-appliance.md)。
