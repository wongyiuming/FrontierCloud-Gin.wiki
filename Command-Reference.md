# 命令参考

业务主节点：`serve`、`healthcheck`、`maintenance`、`verify-backup` 等原生命令。版本更替通过本机隔离升级器，不通过 Web Docker socket。

存储端：`storage-pair`（未配对时打印一次性包）、`storage-status`（只读诊断）、`healthcheck`（校验本机 HTTPS）。部署助手为 `bash scripts/deploy-storage.sh`。

`cluster-release` / `cluster-release-manifest` 和跨节点升级 RPC 已退役。不要使用旧 Wiki 中从节点 GUI 初始化或整群版本分发步骤。维护/恢复命令不是普通新装命令，必须先备份并了解所有权约束。
