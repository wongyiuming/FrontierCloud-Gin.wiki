# 公开镜像发布

公开产品镜像为 `ghcr.io/wongyiuming/frontiercloud-gin-web` 和
`ghcr.io/wongyiuming/frontiercloud-gin-nginx`。Web 同时包含 Go 业务、证书控制器和运维包。
没有 updater、格式转换器或部署控制器镜像依赖。

main 的精确源码 CI 成功后，可信发布计划验证来源；无包写权限的 job 编译，
独立发布 job 校验 OCI、来源、平台和数据库代际再发布不可变 SHA 镜像。
全部要求的组件成功后才推进已验证 latest。别名跨组件不是原子事务。

首次安装可发现 latest；foc 升级验证后固定具体版本和 Digest。
重启不重新解析 latest。拉取/权限/完整性失败就停止，不现场源码编译。
镜像成功不等于生产已更新，也不证明真实节点/浏览器验收已执行。

PR5 专用 bootstrap 工作流和驱动已删除，只保留历史证据；不能用于新 PR 绕过审查或 CI。
旧签名 CD 接收链路不再部署；临时 staging 和生产更新各自独立授权。

详见[当前镜像契约](https://github.com/wongyiuming/FrontierCloud-Gin/blob/main/docs/public-image-delivery.md)。历史 Digest 与发布实录见
[[旧镜像发布记录|Historical-Runtime-Image-Delivery]]，不可直接作为本次升级目标。
