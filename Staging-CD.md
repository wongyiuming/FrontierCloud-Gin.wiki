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
`STAGING_CD_SECRET` 已配置；[真实 GitHub 通知](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37867924168)
成功唤醒了原生升级器。通知返回 202 只代表事件已持久化，不代表部署完成。

构建期间到达的新 CI 事件等待此前的本地升级完成，最长 55 分钟，覆盖
45 分钟构建和八分钟恢复窗口。等待读取专用、标签已核验的升级器控制卷
日志，不依赖交接期间被替换的 web/updater 容器，也不轮询 GitHub。
[PR #3](https://github.com/wongyiuming/FrontierCloud-Gin/pull/3) 已通过测试并合并；
实际构建期间收到的后续成功 CI 已进入此等待链路。

北京时间 2026-10-09 09:40 完成真实链路验收：

- [dev CI #14](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37870577111) 成功，工作流总耗时约十秒，没有重型编译或五节点验证。
- [对应 CD 通知](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37870594667) 成功；EVOXT 接收日志记录了该 CI 和精确 SHA。
- 首次冷构建更新到 `4e32861` 后，等待中的通知正常消费并部署最新 `7051c3da71b7d1d1a13a4f0dcbb136f617e71dfd`。同目标重复唤醒返回 `changed=false`，未重复构建。
- 持久化升级日志为 `state=success`、`phase=complete`，业务版本和升级器运行版本均为上述完整 SHA；本次后续缓存构建、替换和自交接共 84 秒。
- HTTPS `/health/ready` 返回 200，数据库及 Redis 就绪；音乐页返回 200。升级期间的维护 503 不计为验收通过。
- CD oneshot 已正常退出、结果成功，旧 timer 禁用。生产主节点和两个存储节点仍为 `8a6e309`，没有被预发布升级器替换。

以上验证的是事件触发、排队、固定版本部署与服务恢复，不等同于每个业务功能的全量回归，也不是生产升级授权。签名密钥的本地传递副本已删除，密钥值不记录在 Wiki 或应用源码。

同日公开网站安全最终候选 `e033c3ad8f57392cc5e2f41900e7d2abd891d151`
按“开发机全门禁 → 精确 dev CI #17 → 事件 CD → 原生日志与公网完整验收”
顺序通过，PR #4 已合并为 `6adfec485488bdcd8393e856f86896c25929aa1b`，
main/dev CI #18/#19 均成功，20:33:44（北京时间）预发布交接至合并提交。
此前候选的卡拉 OK 重复头由预发布终验拦下，修复后重跑，未将失败候选
晋升 main。详情见 [[公开网站安全基线|Public-Security-Baseline]]。

20:51（北京时间）为切换镜像交付，旧 `Trigger preproduction CD` 工作流已
手动停用；源码测试 CI 保持启用和三分钟上限。独立编译/公开镜像及其
完成后 CD 的新流程当时仍在开发机验证。

22:39:15，新 `Publish native runtime images` 工作流在精确 dev 源码 CI #20
及三个匿名可拉取镜像验证成功后签名唤醒 CD。22:58:44，旧升级器首次桥接
至 `05617629dc8f1bbb6cf029d24724d6f6b142d3b0` 完成，三个运行镜像及
升级器 journal 版本一致、维护解除。公网 HTTPS/CSP/相对 Admin 重定向/
robots/sitemap/HTTP2/readiness 终验通过，同机生产存储和 Cloudreve 未变。
首次桥接是旧 agent 的限额本地构建，不是新 agent 公开镜像直拉路径的
实际证明；下一次升级需继续验证该路径。新流程无五分钟轮询，旧 runner
不再被使用；具体工作流链接见 [[公开镜像交付|Runtime-Image-Delivery]]。

控制器复用原生升级器的维护、固定提交构建、持久化日志、自交接与故障
恢复。构建限一个 CPU、1 GiB 内存且不额外使用 swap；失败不会自动解除
维护屏障。CD 托管的预发布站点禁用手动生产升级入口，避免竞争。

生产仍只接受同仓库审核后的 `dev → main` 发布。
详见 [源码内的操作契约](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/staging-cd.md)。
