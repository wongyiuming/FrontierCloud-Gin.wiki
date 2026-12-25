# 新建主站或存储节点

## 准备主机

每个角色使用独立的 Linux amd64 主机。准备本机 rootful Docker Engine、带镜像锁定功能的 Compose 插件、Bash、curl、grep、timeout、sha256sum 和可用的系统 CA。主机需要能访问 raw.githubusercontent.com、GHCR，主站还需访问 Docker Hub。

部署前阅读[宿主网络要求](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/protocol/v2/native-deployment.md#host-requirements)。端口监控容器具有主机网络和 NET_ADMIN 权限，会操作宿主机防火墙。保留独立的救援入口。已有部署请先看[[重建与回退|Operator-Upgrades]]。

## 复制命令

打开 [v1.0.0 安装命令](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/README.md)，在可写目录的交互式 Bash 中粘贴第一个完整代码块。按提示选择角色，再输入指向本机的公网域名或裸 IPv4 地址，不带协议、端口或路径。主机也须能访问自己的 HTTPS 地址。为首次签发及后续续期保留公网 TCP 80。

| 输入 | 业务端口 | 工作目录 |
| --- | --- | --- |
| `site` 或回车 | TCP 443、3478 和 UDP 3478 | frontiercloud-site |
| `direct` | TCP 443 和 UDP 3478 | frontiercloud-direct |
| `relay` | 主站可访问的 TCP 8443 和 UDP 3478 | frontiercloud-relay |

## 第一次访问

进入对应目录。保留 `compose.yaml`、`compose.override.yaml`、`.env`、数据目录和命名卷。主站访问 `https://你的域名/api/v1/media/admin/login`。存储节点在 HTTPS 就绪后生成配对包，在主站管理界面完成配对、启用及分配容量。密钥与配对包只在私密终端查看，具体命令见 [v1.0.0 安装命令](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/README.md) 下方的 First access。

用一次实际上传、访客播放和拖动进度检查服务。若安装中断，先查[[证书与排障|Operations-and-Troubleshooting]]，保留已生成的身份和数据。