# 架构

跨模块权威文档在 [ARCHITECTURE.md](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/ARCHITECTURE.md)，贡献/晋升规则在 [CONTRIBUTING.md](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/CONTRIBUTING.md)。Wiki 提供运维导航，不复制另一套矛盾的完整架构。

核心是一个业务主节点 + only_stroge 存储节点，无计算工作节点，无整群版本同步。存储保留 Go 签名权限和事务恢复能力，因此不能退化成无状态 Nginx 文件服务器。

## 默认启动配置基线

新装 HTTPS 业务节点只要求五项 TLS/域名/证书/ACME 参数，其他参数均有默认值。默认 Compose 拉取经过 main 发布的公开 latest，不编译，不要求用户填写 SHA。CI/CD、升级与回滚继续使用精确来源和 digest 证据。main-only 标签门禁与本次开发验证见 [[Runtime-Image-Delivery]]；新默认标签尚需本次 PR 合并并完成 main 发布。

本次修复： [PR #7](https://github.com/wongyiuming/FrontierCloud-Gin/pull/7)，dev `ba3c9ed25864df04217edc438dbd9fa7d0e0c935`。开发机实际五参数 HTTPS、真实 Compose 默认值/空值/精确版本与 SQLite/MySQL 配置回归通过；[源码 CI](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/38104312800)、[正常镜像发布与事件 CD](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/38104327778) 均通过。RN 三份运行镜像及 current/target/updater runtime 已匹配该 dev 提交，就绪检查 200；生产存储容器保持原 ID 且健康。尚未合并 main，新默认 latest 标签仍待 main 发布启用。
