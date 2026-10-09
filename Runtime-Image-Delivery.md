# 公开镜像交付

2026-10-09 候选 `05617629dc8f1bbb6cf029d24724d6f6b142d3b0` 已完成
开发机全门禁、dev CI、公开镜像与 EVOXT 首次桥接 CD 验收；
[PR #5](https://github.com/wongyiuming/FrontierCloud-Gin/pull/5) 自动审查发现两条
上传恢复 P1（最大预算耗尽导致轮转饥饿、stat404 与后续普通 delete 之间的
发布竞态），当前不得晋升 main 或部署生产，修复后须重跑精确新 SHA 门禁。
下列数字只记录此候选真实完成的测试，不是无漏洞认证。
生产不会随预发布自动升级。浏览器媒体加密基础不包含在候选中。

维护者后续授权：修复版预发布完整验收后，由助手从生产 Admin GUI 发起
主节点升级，再执行业务回归及 DNSPup 九节点公开安全配置检查；测试失败
继续修复发布。此授权不能绕过 PR、精确 CI、预发布或自动审查门禁。

## 两类 CI 的边界

- [源码 CI #20](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37945544583)：上限三分钟不变。
- [运行契约 #25](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37945544531)：轻量检查，不做五节点验证。
- [独立镜像编译 #1](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/37945544666)：等待同一 SHA 的最新源码 push CI 成功后才运行，三个编译 job 可并行，单个上限十分钟；不把开发机业务回归转移到此工作流。
- Web Go 编译阶段实测 63 秒，updater 18 秒。运行层只含对应二进制、必要静态资源及运行依赖，不打包测试、Python 或 Go 工具链。

镜像公开于同账号 GHCR，三个包分别为 `frontiercloud-gin-web`、
`frontiercloud-gin-nginx`、`frontiercloud-gin-updater`。标签是完整源码 SHA，
实际部署绑定验证过的 manifest digest，而非可漂移标签。

此候选已独立匿名验证的 amd64 digest：

| 组件 | digest |
| --- | --- |
| Web | `sha256:34d40ba6b751cb0b94075fe0215fcfe55cc9fc61af0f0c948801486431202ab2` |
| updater | `sha256:6f0edad01b75449b73a387a3d9bb21ee5d042b460db91da9d5a7b08f8916f624` |
| Nginx | `sha256:f1c76d52389fa6fd43dd4b730ded3a1ffd3d6429189292480c52eddd4d66f60c` |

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
下一次发布还须实际验证无本地编译的公开镜像拉取路径。
