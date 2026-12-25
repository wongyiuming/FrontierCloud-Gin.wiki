# 已有部署的重建与回退

本页保留原链接，方便旧书签访问。v1.0.0 使用固定版本的 Compose 项目，已移除宿主机升级工具和管理界面在线更新功能。首次安装见 [v1.0.0 安装命令](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/README.md)。

## 同版本重启

进入原项目目录。核对 `docker compose config --images` 与原记录一致，保留原始配置、项目名、身份密钥、数据和卷。按[[常用命令|Command-Reference]]启动。新建目录可能生成另一套身份，不能用来试探恢复。

## 更换版本或主机

1. 暂停写入。保存与原镜像匹配的 SQLite 一致性备份、媒体、身份、密钥、环境文件、Compose 文件和镜像摘要，先验证能够恢复。
2. 在隔离的新项目中准备目标版本及匹配数据。先核对数据库结构和身份，避免两套实例同时写入。不同版本没有自动数据库升级路径。
3. 核实 HTTPS、管理员登录、节点关系、读写、播放和拖动进度，再开放写入。
4. 若失败，保持停写，停止新实例，恢复旧配置、旧镜像及其配套数据快照。不要让旧程序打开不兼容的数据库，也不要执行 `down -v`。

[完整重建与回退步骤](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/compose-rebuild.md) · [[发布与数据库|Release-and-Database-Migrations]]