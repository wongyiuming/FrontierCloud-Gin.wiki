# 常用命令

已登记部署的 Linux 宿主机：

| 输入 | 用途 |
| --- | --- |
| `foc` / `foc status` | 状态 |
| `foc version` | 工具版本 |
| `foc upgrade` | 自动选已发布版本，必要时自更新，再确认升级 |
| `foc diagnose` / `foc logs` | 脱敏诊断、受限日志 |
| `foc restart` | 固定镜像重启，不重新解析 latest |
| `foc --directory /absolute/deployment status` | 同机多个部署时明确选择 |

包内二进制名 `./fc` 与全局入口 `foc` 有区别。不要在 Bash 中用裸 `fc` 代替 foc。
首次安装需要 Compose 安装步骤，不能把“宿主机没有 foc”当成已登记部署。

`self-update --revision`、精确选版、`upgrade plan/apply/resume/open`、备份验证、
状态恢复和恢复集是可选或恢复入口，日常升级不需要复制这些参数。
状态恢复和退役的身份/摘要确认仍有意义，无参数升级不取消这些独立保护。

节点迁移、退役的 GUI 与 CLI 调用同一 Master 业务 API；CLI 凭据从标准输入读取，
不放命令参数或 URL。证书控制命令只在 Compose 中运行，不安装宿主机证书服务。
详见[完整命令和边界](https://github.com/wongyiuming/FrontierCloud-Gin/blob/main/docs/operator-manual.md)。
