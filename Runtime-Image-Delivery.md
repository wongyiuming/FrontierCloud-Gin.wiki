# 发布镜像与 Compose 文件

[v1.0.0](https://github.com/wongyiuming/FrontierCloud-Gin/releases/tag/v1.0.0) 的发布提交是 `b404ad47aaa6a0b582945643a7169aa3344f936b`。新主机请复制 [v1.0.0 安装命令](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/README.md) 的第一个代码块。无需克隆 Git 仓库或在服务器上编译。

1. 主站下载该提交的 `docker-compose.yaml`，存储下载 `docker-compose.storage.yaml`。命令把选中的文件保存为 `compose.yaml` 并校验 SHA-256。
2. `FRONTIERCLOUD_REVISION` 使用完整发布提交。主站从 GHCR 拉取 Web、Nginx，从 Docker Hub 拉取 Redis、coturn。两个存储角色使用相同版本的 Web 镜像。
3. Compose 将解析出的镜像摘要写入 `compose.override.yaml`。核对 [发布摘要表](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/public-image-delivery.md) 后再拉取和启动。摘要不一致时应停止并核实发布记录。
4. 后续在该目录运行 `docker compose config --images` 检查解析结果。保留两个 YAML、环境文件以及运行所需数据和卷。只传一个 `-f` 会跳过覆盖文件。

发布新镜像不会自动修改运行中的主机。已有部署见[[重建与回退|Operator-Upgrades]]。