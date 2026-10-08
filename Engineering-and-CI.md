# 工程与 CI

仅 Go/Gin 运行产品。Python 应用源码为不可部署的语法参考，仅 tests / scripts 使用 Python 驱动真实 Gin 测试。没有 Python 分支或混合运行时测试。

Hosted CI 最长三分钟，轻量源代码/策略/JS 烟测，不做 Docker build、真实数据库、竞态、五节点或浏览器验收。重量级验证在开发机串行执行，使用全局锁、CPU/内存上限和独立项目。

五节点为一个业务主节点、两直连存储、两中继存储；主节点分别验证 SQLite/MySQL，四个存储端均为 SQLite 且无 Nginx/升级器。

请区分发现、执行、通过、跳过和未选择的外部门禁；不能用测试总数冒充业务覆盖。[测试退役与替换记录](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/storage-test-retirement.md)。本轮最终发布门禁尚未完成。
