# 架构

跨模块权威文档在 [ARCHITECTURE.md](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/ARCHITECTURE.md)，贡献/晋升规则在 [CONTRIBUTING.md](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/CONTRIBUTING.md)。Wiki 提供运维导航，不复制另一套矛盾的完整架构。

核心是一个业务主节点 + only_stroge 存储节点，无计算工作节点，无整群版本同步。存储保留 Go 签名权限和事务恢复能力，因此不能退化成无状态 Nginx 文件服务器。
