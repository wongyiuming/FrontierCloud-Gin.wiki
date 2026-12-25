# 安装、证书与运行排障

在对应项目目录执行[[常用命令|Command-Reference]]。先确认 `compose.yaml`、`compose.override.yaml`、`.env` 都存在，再按现象排查。

| 现象 | 优先检查 |
| --- | --- |
| 找不到配置文件 | 当前目录、下载结果和 YAML 校验和。新安装请复制完整的 [v1.0.0 安装命令](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/README.md)。 |
| 缺少版本或拉取失败 | 发布提交、镜像摘要、Docker 权限、注册表连通性。不要临时改用本地构建。 |
| 容器健康但 HTTPS 未就绪 | 证书状态、DNS、HTTP-01 的 TCP 80、主机到自身公网 HTTPS 的连通性。 |
| 端口监控失败 | 宿主机的 IPv4 和 IPv6 NAT 表、NFLOG 及容器所需网络权限。 |
| 主站 502 或管理目录 403 | Web 与 Nginx 是否共享项目套接字，转发的 Host、协议、客户端 IP 是否正确。不要扩大网段信任。 |
| 存储离线 | 先核对该节点、证书、地址及既定传输策略。密钥签发成功不代表密文已经可读。 |

`docker compose logs --tail=80 certificate-agent host-port-monitor web` 可查看近期日志。主站另查 Nginx。日志可能含有效配对包，勿公开粘贴。证书服务负责签发与续期，应用版本由管理员维护。

[证书与网络配置](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/storage-certificate-control.md) · [恢复程序](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/compose-rebuild.md)