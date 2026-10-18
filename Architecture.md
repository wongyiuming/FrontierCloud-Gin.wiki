# 架构概览

| 层 | 职责 |
| --- | --- |
| 浏览器 | 原生界面、音视频播放、AES-GCM 媒体加解密、低优先级封面 |
| Master | 唯一业务权威、目录/用户/歌词关系、权限、任务协调 |
| Storage | 完整对象、Range、配额、事务日志、资源和备份服务 |
| certificate-agent | Go 自动签发续期及证书发布，不控制项目升级 |
| 宿主机 foc | 短时运行的运维工具，经 Compose 安装；不是后台服务 |

Web 保持单个 Go 业务进程。媒体路径与 SQL 元数据共同走托管事务，
不能用直接文件/SQL 操作绕开归属和恢复日志。迁移数据只在存储节点间直传。
Backup 是恢复材料，无多主、自动接管或在线复制。

业务容器没有 Docker socket、宿主 PID、systemctl 或任意命令执行权限。
全局 foc 安装仅允许写固定入口、私有后端和部署登记，不安装 systemd 服务。
默认业务和存储 Compose 必须先完成全局 foc 安装。安装器使用已发布的独立 Digest，
不解析候选业务镜像作为宿主机可执行程序；重复启动不降级已有受管理后端。

旧持久字段 Follower、only_stroge 与历史 schema/日志是兼容和恢复材料，不是应全局改名的 UI。
Updater、Compute Worker、格式转换和 Admin 在线升级均已移除。

完整约束以[ARCHITECTURE.md](https://github.com/wongyiuming/FrontierCloud-Gin/blob/main/ARCHITECTURE.md)为准；
产品范围见[当前能力](https://github.com/wongyiuming/FrontierCloud-Gin/blob/main/docs/current-capabilities.md)。
