# 公开镜像交付

2026-10-10 02:18（北京时间），当前修复候选是
`5d24ddeaa8d084807755a4c81fc00569a83f9740`，已推送 dev。
开发机源码、真实 Nginx UA、TLS 浏览器、完整业务/Go race、Gin 原生 API
（SQLite/MySQL）门禁全部通过；恢复调度额外 Linux race 10 轮通过（16.543 秒）。
[源码 CI #22](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37972206747)、
运行契约及仓库策略均成功；[镜像编译 #3](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37972206801)
于 02:18:34（北京时间）成功完成，三个组件随后经独立匿名 registry 查询确认
完整 SHA、来源、平台、schema 与内容 digest。GitHub Codex 自动审查仍在执行。
新预发布未开始：首次受控引导仍需独立授权，main-only CD 密钥隔离必须手动配置。
因此当前禁止合并或升级生产，不将源码修复等同于外部安全设置已经生效。

历史 `5719d243876ce235747a61571c794d2cd956e724` 通过过开发机完整门禁、
dev CI、公开镜像及 EVOXT CD 验收；[PR #5](https://github.com/wongyiuming/FrontierCloud-Gin/pull/5)
随后自动审查新增两条发布链 P1 和一条恢复调度 P2，不能发布该旧候选。
上一候选 `05617629dc8f1bbb6cf029d24724d6f6b142d3b0` 的两条自动审查 P1
已在新候选修复并回归：为超时延期保留预算并检查结果；以节点排他锁下的
非破坏性 absence proof 和持久代际 fence 取代 stat404 后普通 delete。
不把旧候选的测试结果代替新候选，也不将这些门禁宣称为无漏洞认证。

本轮修复项：完整 SHA 镜像重跑严格验证并复用既有 digest、同 SHA/组件跨分支共享
并发组，只有明确缺失才允许发布。这是可信写入者的 write-once 流程，不宣称 registry CAS。
签名通知移到默认 main 的可信 workflow_run，候选仅作为数据，并要求
`staging-cd-main` Environment 只允许 main Branch；必须移除仓库/组织同名密钥副本。
长 sweep 完成后才启动完整 30 秒冷却，不使用会积压 tick 的固定 ticker。
修复版必须重新核对精确候选、CI/CD及自动审查，
不能将这里记录的 `5719d24` 预发布成功解释为已经允许晋升。
生产不会随预发布自动升级。浏览器媒体加密基础不包含在候选中。

维护者后续授权：修复版预发布完整验收后，由助手从生产 Admin GUI 发起
主节点升级，再执行业务回归及 DNSPup 九节点公开安全配置检查；测试失败
继续修复发布。此授权不能绕过 PR、精确 CI、预发布或自动审查门禁。

## 两类 CI 的边界

当前 `5d24dde` 已公开但尚未部署的 amd64 runtime digest：

| 组件 | digest |
| --- | --- |
| Web | `sha256:d1f5cf7cfbd0f00626123f9cdf9c96e390e1f75e2c49cdfb0d9517d9ab71ee1e` |
| updater | `sha256:9416eb10686444e3b448487b4372e53f6015b9d41e70ec5e4e1af42fc95c402f` |
| Nginx | `sha256:1f34c9e3f1342bfd5f358063c6c96168680aad8a4e266263e58afd330a1d7f60` |

这不是预发布或生产安装证明；新的可信 CD 入口仍未启用。

本轮精确 `5719d24`：

- [源码 CI #21](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37964533429) 成功，三分钟上限不变。
- [运行契约 #27](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37964533455) 与 PR 契约 #28 成功；五节点仍只在开发机验证。
- [镜像编译 #2](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37964533448) 的 web、nginx、updater 与签名 CD 通知全部成功。
- 开发机 source/browser/Go business/native API/五节点矩阵全部通过；真实 SQLite、MySQL、预发布升级-交接-回滚测试分别用时 840.63、844.49、837.03 秒，不转移到三分钟 CI。

历史首次候选 `0561762` 的记录：

- [源码 CI #20](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37945544583)：上限三分钟不变。
- [运行契约 #25](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37945544531)：轻量检查，不做五节点验证。
- [独立镜像编译 #1](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37945544666)：等待同一 SHA 的最新源码 push CI 成功后才运行，三个编译 job 可并行，单个上限十分钟；不把开发机业务回归转移到此工作流。
- Web Go 编译阶段实测 63 秒，updater 18 秒。运行层只含对应二进制、必要静态资源及运行依赖，不打包测试、Python 或 Go 工具链。

镜像公开于同账号 GHCR，三个包分别为 `frontiercloud-gin-web`、
`frontiercloud-gin-nginx`、`frontiercloud-gin-updater`。标签是完整源码 SHA，
实际部署绑定验证过的 manifest digest，而非可漂移标签。

历史 `0561762` 已独立匿名验证的 amd64 digest（其 updater 仅作已验证桥接工具，不发布其旧 Web）：

| 组件 | digest |
| --- | --- |
| Web | `sha256:34d40ba6b751cb0b94075fe0215fcfe55cc9fc61af0f0c948801486431202ab2` |
| updater | `sha256:6f0edad01b75449b73a387a3d9bb21ee5d042b460db91da9d5a7b08f8916f624` |
| Nginx | `sha256:f1c76d52389fa6fd43dd4b730ded3a1ffd3d6429189292480c52eddd4d66f60c` |

本轮 `5719d24` 已实际安装并匿名核对的 amd64 digest：

| 组件 | digest |
| --- | --- |
| Web | `sha256:73519641ffc4125cd2c6bddb53ed99c4996c23f8baa47e74685f305964db7308` |
| updater | `sha256:c416d770f87d3ff7b62704eeec80c2e7c65a48d098372cdc3f8aeaf943eb9b41` |
| Nginx | `sha256:8112e5e96b0c577d53c7b4a40f77b6821d56f90e8ea63d95edce62b20757965c` |

## 拉取与安全回退

先严格验证匿名 GHCR manifest 的原始 digest、唯一平台、来源标签、
源码 SHA、组件、schema 与发布格式，再拉取不可变 digest。网络、权限、
5xx、篡改、标签错误均应停止，不能把失败解释成“没有镜像”。
只有规范 manifest 的明确不存在或当前平台缺失，才允许固定源归档的
限额本地编译。开发测试 fixture 可显式选 local，不是生产隐式降级开关。

Compose 先 prepare-images 再 `up --no-build`；原生升级器同样优先拉取，
并保留当前及唯一上一版供回滚，不全局 prune、不删数据卷。

## CD 实测边界

只有 dev 源 CI 成功且全部镜像公开验证成功后签名唤醒预发布；main、
PR、失败或取消不唤醒。202/通知成功只证明事件持久化，必须另查原生
journal complete、三个实际运行版本、updater 自交接及公网就绪。

22:58:44（北京时间）旧 agent 完成上述候选首次桥接，自此升级器具有
公开镜像支持；首次桥接仍做了一次 1 CPU/1 GiB 本地构建，不冒充直拉
路径通过。已清理闭合构建的 SDK/source 临时镜像，保留 current/previous。
本轮 `5719d24` 于北京时间 01:13:22 开始、01:13:46 完成，原生任务耗时
24 秒，三组件实际 image ID 均等于经匿名 manifest 验证的公开 CI 镜像。
公网 HTTP/2、唯一 nonce CSP、安全响应头、robots/sitemap、相对 Admin 重定向、
404 安全头、数据库/Redis就绪及维护释放全部通过；CD服务回到 inactive/success，
五分钟轮询 timer 仍禁用。EVOXT 的生产存储容器仍是原 `8a6e309`，本轮未变。

生产当前仍是 `8a6e309`；其旧 agent 强制源码构建，不能靠预拉镜像绕过。
仅控制容器 A→B 的真实开发机 inspect-clone 桥接已通过，身份、密钥、目录关联、
测试媒体和旧业务容器均保持不变。最终真实 main 的 A→B→C 验收、一次性生产
控制器桥接授权及两个存储节点的独立更新授权尚未完成；不伪造 idle 或绕过发布校验。
