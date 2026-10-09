# 工程与 CI

仅 Go/Gin 运行产品。Python 应用源码为不可部署的语法参考，仅 tests / scripts 使用 Python 驱动真实 Gin 测试。没有 Python 分支或混合运行时测试。

Hosted CI 最长三分钟，轻量源代码/策略/JS 烟测，不做 Docker build、真实数据库、竞态、五节点或浏览器验收。重量级验证在开发机串行执行，使用全局锁、CPU/内存上限和独立项目。

五节点为一个业务主节点、两直连存储、两中继存储；主节点分别验证 SQLite/MySQL，四个存储端均为 SQLite 且无 Nginx/升级器。

请区分发现、执行、通过、跳过和未选择的外部门禁；不能用测试总数冒充业务覆盖。[测试退役与替换记录](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/storage-test-retirement.md)。此前迁移验收已完成，见 [[验证证据|Audit-and-Validation]]；每次新发布仍需验证自己的精确源码提交，不能继承旧版本“已通过”的结论。

当前标准流程为：开发机测试通过 → 推送 dev → 精确 dev CI 成功 → EVOXT 事件 CD 完成、运行版本匹配及公开行为验收 → 创建 dev → main PR → 检查与 GitHub 自动审查 → 合并。生产由维护者手动升级，不能将以前一次性跳过预发布的授权套用到本轮。
