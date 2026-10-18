# 历史快照：Command-Reference

> 以下原文来自 Wiki 提交 `5424069cbf2e5ca8f355e7383462fd4741beafa3`，保留当时内容。
> 原文中的“当前”、待发布、updater、CD 或命令只描述当时，不是现行操作。
> 现行说明见 [[Command-Reference]]。

# 命令参考

## 当前运维入口（2026-10-14）

当前 updater 清理交付见 [PR #15](https://github.com/wongyiuming/FrontierCloud-Gin/pull/15)，公开版本为 `fc6adc75c7cdb9064163f938a31f176add843e0a`。源码、Updater 镜像发布、fc 的 Updater 校验与旧 CD 入口已移除。保留证书 `certificate-agent`，它只负责 TLS 生命周期，不承担项目升级。

当前发布只编译、发布 Web/Nginx 两种镜像；证书 agent 使用 Web 镜像中的证书命令。升级由每台主机显式执行 `fc upgrade plan/apply/open`，无自动整群发布、后台 Docker socket 升级或现场源码编译。数据库代际为 7，本次没有 DDL 变化。

现行命令、备份和恢复边界见 [[fc 手动升级与边界|Operator-Upgrades]]，源码契约以 main 的 [运维手册](https://github.com/wongyiuming/FrontierCloud-Gin/blob/main/docs/operator-manual.md) 和 [升级契约](https://github.com/wongyiuming/FrontierCloud-Gin/blob/main/docs/operator-upgrade.md) 为准。RN 预生产和外部 CD 已退役，不能声称完成 live staging 验收。

本次生产执行状态见 [[fc 手动升级与边界|Operator-Upgrades]]；公开发布成功不等于生产更新完成。

<details>
<summary>2026-10-11 及此前的历史记录（旧命令及版本不用于当前部署）</summary>


查看自己实例的 Admin Key、metrics token 和恢复密钥，见 [[部署与配置|Deployment-and-Configuration#查看当前实例密钥]]。RN 预发布和 CD 已撤销，旧预发布容器命令不可用于当前环境。

业务主节点：`serve`、`healthcheck`、`maintenance`、`verify-backup` 等原生命令。版本更替通过本机隔离升级器，不通过 Web Docker socket。

存储端：`storage-pair`（未配对时打印一次性包）、`storage-status`（只读诊断）、`healthcheck`（校验本机 HTTPS）。部署助手为 `bash scripts/deploy-storage.sh`。

`cluster-release` / `cluster-release-manifest` 和跨节点升级 RPC 已退役。不要使用旧 Wiki 中从节点 GUI 初始化或整群版本分发步骤。维护/恢复命令不是普通新装命令，必须先备份并了解所有权约束。

dev / PR #9 的证书命令全部由 Compose 容器运行：`init-certificate` 初始化固定挂载卷后退出；`certificate-agent` 自动管理配置域名的生命周期；`certificate-healthcheck` 检查控制器存活，`certificate-status` 为只读状态，`certificate-ready` 验证证书及真实 HTTPS 一致性。不要复制产品二进制到宿主机或安装 systemd / sysusers。

AdminGUI 只读展示状态并允许受保护的证书及私钥下载，没有上传、路径输入、手动续签或续期策略开关。业务 80/443 固定；Direct 存储 443，Relay 使用高位通信端口，存储 HTTP-01 只在验证期间占用 80。详见 [[部署与配置|Deployment-and-Configuration]]。

</details>
