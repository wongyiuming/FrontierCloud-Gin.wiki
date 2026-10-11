# 命令参考

查看现有 Admin Key、metrics token、恢复密钥及预发布的完整 Compose 命令，见 [[部署与配置|Deployment-and-Configuration#查看现有密钥含预发布]]。预发布最短命令：`docker exec frontiercloud-staging-web-1 cat /run/frontiercloud-secrets/admin_key`。

业务主节点：`serve`、`healthcheck`、`maintenance`、`verify-backup` 等原生命令。版本更替通过本机隔离升级器，不通过 Web Docker socket。

存储端：`storage-pair`（未配对时打印一次性包）、`storage-status`（只读诊断）、`healthcheck`（校验本机 HTTPS）。部署助手为 `bash scripts/deploy-storage.sh`。

`cluster-release` / `cluster-release-manifest` 和跨节点升级 RPC 已退役。不要使用旧 Wiki 中从节点 GUI 初始化或整群版本分发步骤。维护/恢复命令不是普通新装命令，必须先备份并了解所有权约束。

待发布的证书命令由 Compose 容器运行：`init-certificate` 初始化固定挂载卷后退出；`certificate-agent --container` 提供固定域名控制；`certificate-healthcheck` / `certificate-status` 用于容器内只读诊断。不要把二进制复制到宿主机或安装 systemd / sysusers。主节点从 Nodes 控制申请与续期，私钥不上传。显式共享 HTTP-01 与默认临时 80 的 Compose 配置见 [[部署与配置|Deployment-and-Configuration#待发布compose-存储证书服务]]。
