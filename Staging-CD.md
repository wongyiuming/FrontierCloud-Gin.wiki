# EVOXT 预发布 CD

`ml.520mall.cc` 为独立业务主节点，使用 `frontiercloud-staging` 项目。
数据、身份、密钥、Redis 和升级器控制卷均不与生产存储共享。
生产存储实例只占高位端口，不占用 80/443。

2026-10-08 本次生产迁移由维护者明确豁免预发布验收：开发机验证通过、
`dev → main` PR 审查合并后直接切换生产。EVOXT 仅准备配置，不启动服务
或 CD 计时器；这不代表预发布验收通过。后续通过首次公网 HTTPS 验收后启用
专用 systemd timer，每五分钟检查新仓库 `dev` 的最新确切 SHA 和对应
最新成功 push CI。不是随意拉取分支源码运行，也不是生产发布授权。

控制器复用原生升级器的维护、固定提交构建、持久化日志、自交接与故障
恢复。构建限一个 CPU、1 GiB 内存且不额外使用 swap；失败不会自动解除
维护屏障。CD 托管的预发布站点禁用手动生产升级入口，避免竞争。

生产仍只接受同仓库审核后的 `dev → main` 发布。
详见 [源码内的操作契约](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/staging-cd.md)。
