# 发布与数据库迁移

仓库只有 dev/main：dev 开发，审查与精确源码 CI 通过后 dev → main 合并，
合并树必须与审查树一致。随后 main CI 成功触发可信公开镜像发布。
源码审查、CI、镜像发布和生产更新是四个不同结果，合并不会自动部署。

正常生产更新使用每台主机的 `foc upgrade`。首次工具引导、部署配置变更和跨主机迁移
是独立操作。新发布仍在构建时可选上一个已验证公开版本，不会拿构建中的字节部署。

## 数据库代际

当前代际为 **7**。同代际版本更新也更换代码/镜像，不能把每次发布都说成 DDL 更新。
当前 foc 归档与升级路径接受来源 6 或 7；底层 release-prepare 虽有 4/5-to-7 逻辑，
也不能据此声称 foc 已支持那些来源代际。旧快照和迁移校验必须保留。

升级恢复点默认仅包含数据库、配置、身份密钥、证书和控制状态，不复制媒体、歌词、录音正文。
原挂载必须保留。完整灾备和同一 Docker Engine 的协调恢复集另有显式流程，
不能把多个独立跨主机备份冒称一致恢复集。

代码回退不反向执行 DDL。开放后的新写入不在之前恢复点内，恢复前必须明确保留/协调。
切换 DB_TYPE 或重建身份不能代替数据迁移。

详见[Schema](https://github.com/wongyiuming/FrontierCloud-Gin/blob/main/migrations/README.md)、[升级](https://github.com/wongyiuming/FrontierCloud-Gin/blob/main/docs/operator-upgrade.md)、
[恢复集](https://github.com/wongyiuming/FrontierCloud-Gin/blob/main/docs/operator-recovery-sets.md)。
