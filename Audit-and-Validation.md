# 审计与验收

## 2026-10-11 自动 TLS / Go 应用候选

[PR #9](https://github.com/wongyiuming/FrontierCloud-Gin/pull/9) 尚未合并。当前候选 `e2b060aa2c8b2b14856a3f4697fb67114bfdb2c6`；不要把候选镜像、开发机验收或历史生产切换当作当前 main 已部署。

最终源码轻量检查发现 197 个 Python 测试，195 个通过、2 个明确跳过；9 个发布策略检查、JavaScript smoke、schema/assets、英文注释、CPU 与 CI 预算检查通过。[精确 dev CI](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/38143039862)、协议与分支检查通过。

完整开发机基线在 `40931ee05c0e6d641717209b908c9bae533e6c33` 执行：

- 全部 Go 单元与 race；真实 MySQL/Redis 业务、API、进程停写、Nginx 维护，以及 SQLite/MySQL Compose 部署通过。
- HTTP 默认、仅 TLS_ENABLED/SERVER_NAME 两值的真实 Compose；本地测试 CA 的 Business/Direct/Relay 首次签发、重建恢复、续期、Go 热加载、首次配对与临时 80 释放通过。
- 真实 Chromium：证书状态与移动端布局，浏览器 ECDH 证书/私钥解包及身份、nonce、密文、指纹篡改拒绝；媒体加密选择、上传、Range/拖动/连续播放、下载、删除/重命名、录音与歌词通过。真实 TLS 1.2/1.3、HTTP/2、旧 TLS 拒绝及 CSP/维护恢复通过。
- 默认 SQLite/MySQL 无 Python 应用启动、数据库/Redis/Web 重启和容器 IP 变化后的恢复通过。
- 一 Master、两 Direct、两 Relay：SQLite 277.94 秒、MySQL 389.60 秒；节点身份、串行 STUN、媒体/备份/录音、Master 镜像交接及回退、持久化与五次空闲 CPU 检查通过。测试容器保持规定的一核业务边界。
- 可选旧外部证书迁移脚本的真实隔离容器测试通过：发现正在使用的证书、验证、独立备份、新私有卷暂存、拒绝覆盖、Go 控制器接管和真实 HTTPS 指纹一致；原旧服务保持运行。使用私有 CA，不冒充生产 CA 迁移。

最终两次修正补齐 CI Web 镜像自动 TLS 能力标记，并跳过未声明 STUN/证书能力的历史节点；完整媒体矩阵的业务路径没有改动。最终提交已复验源码、Node/Updater/Certificate Go race 和真实浏览器（含旧节点按钮禁用）；全部通过。三种最终公开镜像的匿名证明及拉取通过，Web/Nginx 的自动 TLS 标记完整。SQLite/MySQL 的真实七服务升级、updater 自交接、回退、实际 HTTPS 指纹、媒体及 secret 保持均通过，隔离资源已清理。

[最终镜像发布](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/38143057856) 的三项编译与三项发布成功；旧预发布通知失败、latest 推进跳过。不可变 digest 见 [[运行镜像交付|Runtime-Image-Delivery]]。最终源码 + 最终不可变公开镜像的五节点矩阵已通过：SQLite 275.02 秒、MySQL 309.99 秒，共 585.02 秒；配对、证书查询、串行实际 UDP STUN、明文/加密各存储路径、Range/授权复用、录音/删除/备份、离线/重启恢复、Master 镜像交接与回退、身份/会话/加密数据持久化均通过。每个数据库组合均完成五次连续一秒空闲采样，五个一核 Web 全部低于 20%。隔离容器、网络、卷及私有工作目录已核实清理。

**未通过 / 未执行不能算通过：** 独立 `test-go-updater.sh` 的首个 SQLite 源码构建 fixture 在 building 阶段超时，随后 MySQL 和隔离 CD case 未执行。原 `source.go` 与 `Engine.Build` 相对 main 未改；未确定根因。按照所有者明确指示，本次不扩展修理旧滚动/源码构建路径。无 DNS-01 API 集成；未实测物理宿主重启与真实生产 CA 首次迁移。

RN 预发布及外部 CD 已按所有者授权撤销，生产存储和其他应用保留；`STAGING_CD_ENABLED=false`。旧 main 通知器在镜像发布成功后仍可能失败，这不是镜像发布成功或 live CD 验收的替代证明。没有当前 live staging 验收；没有授权合并 PR #9 或部署新 TLS 生产 Master。

剩余 Python 文件仅 `scripts/` 23 个与 `tests/` 39 个；应用 `app/`、`main.py`、Python updater 已移除。保留 Python 运维、迁移与测试驱动。三种最终不可变公开 Web/Updater/Nginx 镜像还在只读、无网络隔离容器中实际检查，均无 Python 解释器及应用入口。

[自动 TLS 审计](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/automatic-tls-audit.md)；[首次迁移与恢复](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/automatic-tls-migration.md)。

## 历史验收记录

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
