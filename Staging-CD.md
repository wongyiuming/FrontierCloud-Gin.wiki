# EVOXT 预发布 CD

`ml.520mall.cc` 为独立业务主节点，使用 `frontiercloud-staging` 项目。
数据、身份、密钥、Redis 和升级器控制卷均不与生产存储共享。
生产存储实例只占高位端口，不占用 80/443。

2026-10-08 本次生产迁移由维护者明确豁免预发布验收：开发机验证通过、
`dev → main` PR 审查合并后直接切换生产。EVOXT 仅准备配置，不启动服务
或 CD；这不代表当时预发布验收通过。

2026-10-09，维护者重新授权启动预发布：EVOXT 独立主节点已启动，公网
HTTPS 就绪检查通过。生产存储实例在同机的 8443 端口，身份、数据和密钥
完全隔离。旧的五分钟 CD timer 已停用，且已从源码移除。

新的 CD 由 `dev` 的 `docker.yml` push CI **成功完成**事件触发，失败、取消、
main、PR 和外仓库不触发。独立的 `workflow_run` 工作流只发送签名唤醒，
不检出触发提交、不持有 SSH/root/Docker 权限，不在 GitHub 编译部署。
部署端仍独立核验最新确切 dev SHA 和对应最新成功 CI；不是收到通知就
执行通知里的代码，也不是生产发布授权。

接收端为独立低权限 Go 服务（9443、64 MiB 上限、10% CPU 配额），通过
HMAC-SHA256 校验通知，拒绝过期事件并持久化去重。systemd path 消费
持久化事件后唤醒部署器，没有周期轮询或定时后备任务。GitHub Secret
`STAGING_CD_SECRET` 的配置及真实 GitHub 事件链路尚待完成；不能把接收
端的本地签名测试当作端到端 CD 已完成。

控制器复用原生升级器的维护、固定提交构建、持久化日志、自交接与故障
恢复。构建限一个 CPU、1 GiB 内存且不额外使用 swap；失败不会自动解除
维护屏障。CD 托管的预发布站点禁用手动生产升级入口，避免竞争。

生产仍只接受同仓库审核后的 `dev → main` 发布。
详见 [源码内的操作契约](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/staging-cd.md)。
