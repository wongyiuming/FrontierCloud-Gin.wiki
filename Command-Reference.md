# 常用命令与使用目录

首次部署使用 [v1.0.0 安装命令](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/README.md)。以下命令在该步骤创建的角色目录内执行。保留镜像锁和项目名，不要单独指定主文件。

## 核对配置与运行状态

```bash
docker compose config --images
docker compose ps -a
docker compose exec -T web /app/frontiercloud certificate-status </dev/null
docker compose exec -T web /app/frontiercloud certificate-ready </dev/null
```

若证书仍在签发，稍后再次检查。主站还需用 HTTPS 登录并打开媒体目录。

## 启动同版本、镜像已在本机的项目

```bash
docker compose up -d --no-build --pull never --wait --wait-timeout 600
```

## 未配对的存储节点

仅在私密终端生成配对包，五分钟内交给主站管理界面。

```bash
docker compose exec -T web /app/frontiercloud storage-pair </dev/null
```

[[证书与排障|Operations-and-Troubleshooting]] · [[重建与回退|Operator-Upgrades]]