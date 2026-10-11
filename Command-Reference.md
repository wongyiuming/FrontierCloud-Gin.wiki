# 命令参考

查看自己实例的 Admin Key、metrics token 和恢复密钥，见 [[部署与配置|Deployment-and-Configuration#查看当前实例密钥]]。RN 预发布和 CD 已撤销，旧预发布容器命令不可用于当前环境。

业务主节点：`serve`、`healthcheck`、`maintenance`、`verify-backup` 等原生命令。版本更替通过本机隔离升级器，不通过 Web Docker socket。

存储端：`storage-pair`（未配对时打印一次性包）、`storage-status`（只读诊断）、`healthcheck`（校验本机 HTTPS）。部署助手为 `bash scripts/deploy-storage.sh`。

`cluster-release` / `cluster-release-manifest` 和跨节点升级 RPC 已退役。不要使用旧 Wiki 中从节点 GUI 初始化或整群版本分发步骤。维护/恢复命令不是普通新装命令，必须先备份并了解所有权约束。

dev / PR #9 的证书命令全部由 Compose 容器运行：`init-certificate` 初始化固定挂载卷后退出；`certificate-agent` 自动管理配置域名的生命周期；`certificate-healthcheck` 检查控制器存活，`certificate-status` 为只读状态，`certificate-ready` 验证证书及真实 HTTPS 一致性。不要复制产品二进制到宿主机或安装 systemd / sysusers。

AdminGUI 只读展示状态并允许受保护的证书及私钥下载，没有上传、路径输入、手动续签或续期策略开关。业务 80/443 固定；Direct 存储 443，Relay 使用高位通信端口，存储 HTTP-01 只在验证期间占用 80。详见 [[部署与配置|Deployment-and-Configuration]]。
