# 审计与验收

旧仓库历史审计不自动认证新仓库发布。Bootstrap 分支、镜像标签、单元测试或 CI 绿色均不单独构成完整发布证明。

最终开发机验证针对 `07ab30726ddbd1924e9b841db693f710fb7faef0`，合并 main `8a6e30975c109d6f59763dbc5f43e33935e71bd6` 与之完全同树。CI 仅轻量检查，完整验证不放进 CI。

- Gin 默认/API 黑盒：SQLite、MySQL 均通过。
- 五节点私有 CA 矩阵：SQLite 259.84 秒、MySQL 281.21 秒，均通过。
- 真实业务、进程停写、Nginx 维护、完整 Go race 检查通过；SQLite/MySQL Compose 部署检查通过。
- 真实原生升级及回退：SQLite 768.07 秒、MySQL 804.33 秒，均通过。
- Nginx UA/空上游耗时的四项真实测试通过；冷编译限 1 CPU / 1 GiB，未发生 OOM。
- Go JSON 测试日志中的 586 个 pass 事件、15 个 skip 事件涉及 28 个包；事件数不是测试定义数，不能与旧 Python 测试数量直接等同。
- 分类页真实浏览器隔离测试中，即使观测脚本下载不返回，目录仍可显示；不是特斯拉车机弱网验收。

生产迁移于 2026-10-09 完成，数据保持证据见 [[发布与迁移|Release-and-Database-Migrations]]。EVOXT 预发布按本轮明确授权跳过，未运行、未启动 CD，不能把它计为通过。

随后维护者另行授权启动预发布。2026-10-09 09:40（北京时间），真实 dev CI 成功事件已完成 EVOXT 签名通知、构建期间事件等待、精确提交部署和升级器自交接。当时预发布业务及升级器均为 `7051c3da71b7d1d1a13a4f0dcbb136f617e71dfd`，日志成功、就绪及音乐页 200；这不追溯改变此前生产切换的豁免记录。后续安全版本的完整开发机、CI、CD 与发布证据见 [[公开网站安全基线|Public-Security-Baseline]]。见 [[EVOXT 预发布 CD|Staging-CD]]。

[源仓库验证边界](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/validation-and-promotion.md)；[测试变更清单](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/storage-test-retirement.md)。
