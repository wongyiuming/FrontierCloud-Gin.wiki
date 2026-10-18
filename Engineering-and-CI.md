# 工程与验收

当前唯一发布路径是本仓库 dev → main，不创建其他分支，不改写历史。
前端必须为 HTML/CSS/原生 JavaScript，不引入框架运行时或渲染引擎。

轻量源码/策略/JS 检查在 hosted CI 中并行执行，每个测试 job 上限三分钟。
真实 SQLite/MySQL、Go race、浏览器、Docker 和五节点验收在隔离开发机运行。
五节点为一 Master、两 Direct、两 Relay；更换 Master 数据库做两轮，Storage 使用 SQLite。

通过源码测试不代表真实浏览器、公开镜像、TLS 或全量业务矩阵已经通过。
分别记录发现、执行、通过、失败、跳过和未选中的用例。不要用历史源码的验收冒充新版本。
Go 事件可用 scripts/check_test_evidence.py 检查必须通过的具体 gate。

发布工作流在可信 main 上等待精确 CI 成功，编译与有写权限的发布 job 分离，
编译每组件十分钟，发布/别名提升三分钟；不能把数据库或浏览器验收塞进编译。
公开发布只包含 Web/Nginx，证书控制器与 foc 后端位于 Web 镜像。

旧 CD 已移除。RN 临时预发布按 [[Staging-CD]] 的独立状态与授权安排，
本地模拟、被跳过的外部 gate 和没有启动的 staging 均不能报告为通过。

详见[贡献规范](https://github.com/wongyiuming/FrontierCloud-Gin/blob/main/CONTRIBUTING.md)与[验收范围](https://github.com/wongyiuming/FrontierCloud-Gin/blob/main/docs/validation-and-promotion.md)。
