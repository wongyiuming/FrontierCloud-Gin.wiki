# 候选版本冻结与发布

`pre-release` 是 Git 分支。独立公网预发布实例和外部 CD 接收器已移除。无需重建公网预发布环境。

1. 在 `dev` 修复并验证。确认精确提交的 CI 成功后，通过同仓库 PR 进入 `pre-release`。
2. 冻结候选版本，核对源码树，并在开发机隔离环境复验。发现阻塞问题时回到 `dev` 修复并重新冻结。
3. 记录公网 DNS、NAT、运营商链路、真实 CA 和长时间运行等未覆盖项及回退办法。得到发布确认后，才通过 `pre-release` 到 `main` 的 PR 正式发布。
4. 核对正式提交、镜像摘要、标签和发布说明。生产部署由运维人员另行执行，仓库发布不会自动重建生产容器。

[冻结检查清单](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/staging-cd.md) · [[工程与验收|Engineering-and-CI]] · [[历史记录索引|Historical-Index]]