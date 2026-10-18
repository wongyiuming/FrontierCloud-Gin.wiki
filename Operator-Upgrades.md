# 日常 foc 升级

已安装全局 foc 并登记部署的主机，登录后直接执行：

```sh
foc upgrade
```

核对目标、数据库代际和状态备份空间，输入 `y`。无需复制版本号、计划文件、摘要或 NodeID。
工具自动选择已审查且 CI、公开发布成功的 main 版本，必要时更新工具，再进行业务升级。
Master、Direct、Relay 分别登录各自主机执行；没有整群自动升级。

最新 main 仍在 CI、镜像编译或发布时，会说明阶段并尝试上一个已验证公开版本。
已经是该版本就无需更新。网络、权限和完整性错误停止操作，不冒充“镜像尚未编译”。

更新顺序：来源与镜像校验 → 停写 → 状态恢复点 → 目标准备 → 托管读取验证 → 开放。
媒体、歌词和录音正文不复制进升级备份，保留原挂载。代码回退不回退数据库 DDL。
MySQL 还需要停止外部写入者并确认；工具不能替你证明外部程序已停止。

中断后重输 `foc upgrade`，优先继续已记录且可恢复的目标。失败封闭、受控恢复和未知锁
需要检查，不会自动恢复旧数据库或强行开放。新增服务、挂载、环境配置不在普通镜像升级范围。

旧工具不支持无参数升级时，才需要一次明确版本的 `foc self-update --revision FULL_PUBLISHED_MAIN_SHA`。
精确选版和分阶段命令属于可选高级操作，见[源码升级契约](https://github.com/wongyiuming/FrontierCloud-Gin/blob/main/docs/operator-upgrade.md)。
首次全局安装见 [[安装与配置|Deployment-and-Configuration]]。
