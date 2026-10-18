# RN 临时预发布与已退役 CD

2026-10-11 的旧 RN 预发布及外部 CD 已退役；2026-10-15 另行授权临时隔离 RN 预发布。
后者不恢复旧接收器、签名通知、updater 或旧身份。

- 使用独立 Compose 项目、数据、密钥、身份和网络，不加入或挂载生产集群。
- 可临时使用 80/443；生产 Relay 虽常驻 8443，证书 HTTP-01 仍临时需要 80。
  启动前检查/协调，不能因为空闲就长期占住。
- 验收后默认停服务，保留 Compose 和数据；需要验收再启动。
- 明确记录实际运行源码、输入与结果。留有配置或获得启动授权不等于运行/验收成功。

没有自动推送到 RN 或整群发布。CI、公开镜像发布和生产升级互不代替。
详见[源码 staging 约束](https://github.com/wongyiuming/FrontierCloud-Gin/blob/main/docs/staging-cd.md)。旧 CD 操作只保留在
[[历史记录|Historical-Staging-CD]]，不用于现行部署。
