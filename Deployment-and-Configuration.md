# 部署与配置

本轮存储架构仍在验证；新装步骤不能当成原盘无损迁移步骤。

业务主节点默认 Gin + SQLite，唯一数据库替代是 Gin + MySQL。业务 Compose 保留 Nginx、Redis、可选 MySQL、coturn 和本机升级器。

存储端使用独立的 `docker-compose.storage.yaml`，模式名是 `only_stroge`。仅一个 Go HTTPS 容器常驻，两个初始化容器结束后退出。不部署数据库容器、Redis、Nginx、播放器、Admin GUI 或升级器。

参考 [.env.storage.example](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/.env.storage.example) 与[存储部署契约](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/storage-appliance.md)。提供证书域名和高位端口（默认 8443）；禁止存储端占用 80/443。生成配对包后五分钟内在主节点导入。

部署助手从指定提交的 Git archive 构建 Web 镜像，随后 `--no-build` 启动；不得将未提交代码贴上已发布 SHA。
