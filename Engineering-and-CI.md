# 工程约束与验收分工

应用采用 Go、Gin 和 SQLite。前端只使用原生 HTML、CSS、JavaScript 与浏览器 API。构建和测试依赖不能进入交付界面。改动跨模块行为前先读[架构约束](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/ARCHITECTURE.md)和[贡献指南](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/CONTRIBUTING.md)。

## 代码审查与源码检查

修复在 `dev` 拆分提交并配套回归。托管 CI 执行轻量检查，提交通过后以同仓库 PR 进入 `pre-release`。核对提交和合并前后的 Git 树。候选版本冻结后重复源码、依赖、安全、部署与回归审查。

## 开发机验收

- 用独立数据、密钥、私有 CA 和隔离网络验证主站、Direct、Relay 及服务重建。端口监控会影响宿主网络，必须保护 SSH 管理通道。
- 用真实浏览器验证登录、权限、加密上传、播放、拖动、切歌和断线恢复。记录故障条件、业务结果、跳过项和回退路径。
- 发布说明要区分开发机模拟与真实公网验证。禁止对生产服务注入故障。

[验证清单与测试入口](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/validation-and-promotion.md) · [浏览器隔离测试](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/private-browser-acceptance.md) · [[候选版本|Staging-CD]]