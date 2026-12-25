# 版本选择与 SQLite 数据恢复

主站和存储节点应使用同一发布提交的镜像。v1.0.0 采用 SQLite，不提供 MySQL 业务库选项。发布、拉取镜像和部署是独立步骤。首次安装见 [v1.0.0 安装命令](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/README.md)，续用原数据前先阅读[重建与恢复手册](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/compose-rebuild.md)。

## 启动提示数据库结构不匹配

1. 停止写入并保留原始数据库、媒体、密钥、身份、配置和旧镜像摘要。只在隔离副本上排查。
2. 查看 Web 容器日志中具体的缺表、缺列、字段类型、约束和索引差异。用同一目标版本初始化的空数据库作为参考，比较表结构和 `PRAGMA table_xinfo` 结果。
3. 不同结构的数据需在产品外明确处理字段映射、必填值与冲突。在准备好的副本上执行 `PRAGMA integrity_check` 和 `PRAGMA foreign_key_check`。不要靠更改版本号跳过结构检查。
4. 核对启动身份、节点归属、读写和播放。若失败，按[[重建与回退|Operator-Upgrades]]恢复原版本及其配套数据。

发布分支流程见[[候选版本|Staging-CD]]，镜像校验见[[发布镜像|Runtime-Image-Delivery]]。