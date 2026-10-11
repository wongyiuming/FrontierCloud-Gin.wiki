# 部署与配置

本轮存储架构仍在验证；新装步骤不能当成原盘无损迁移步骤。

业务主节点默认 Gin + SQLite，唯一数据库替代是 Gin + MySQL。业务 Compose 保留 Nginx、Redis、可选 MySQL、coturn 和本机升级器。

## 五参数默认启动基线（已启用）

本次 dev 已实现新装默认启动：`.env` 只需填写以下五项，证书文件和 ACME 目录必须存在。

```dotenv
TLS_ENABLED=true
SERVER_NAME=4399.com
SSL_CERT_PATH=/etc/letsencrypt/live/4399.com/fullchain.pem
SSL_KEY_PATH=/etc/letsencrypt/live/4399.com/privkey.pem
ACME_WEBROOT=/var/www/certbot
```

```bash
docker compose up -d --wait
```

其他参数均有默认值：公开 GHCR 的 main 发布 `latest` 镜像、SQLite、`./data`、项目 `frontiercloud-gin`、80/443/3478 端口，以及首次启动自动生成的持久密钥。默认 Compose 无构建指令，不再要求填写 `FRONTIERCLOUD_REVISION`，不依赖主机 Python 或手工准备镜像。无 `.env` 时同一命令使用 HTTP/localhost。

`latest` 已启用：PR #7 已合并，main 源码 CI、三个精确版本镜像发布和 main-only 标签更新全部成功。开发机匿名检查确认三个公开 latest 的 manifest/config 来源、schema 与精确版本均匹配 main `3c998bc112db2a3ba3f69b360d8a02cf57a0ec37`。dev 推送本身不会更新这些标签。

已有宿主机服务占用默认端口时，可选配置 `HTTP_PORT`、`HTTPS_PORT`、`WEBRTC_STUN_PORT`，独立实例同时设置不同项目名和数据目录。EVOXT 当前 80 端口是保留给生产/Cloudreve 证书续期的共享 ACME 服务，不能直接占用。更换 `.env` 不能迁移旧数据库或身份。`FRONTIERCLOUD_REVISION=<已发布完整 SHA>` 仍可选用于固定版本。

标准项目基线见 [ARCHITECTURE.md](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/ARCHITECTURE.md#fresh-start-configuration-baseline)。

## 查看现有密钥（含预发布）

预发布位于 RN：`root@23.238.8.233`、SSH 8964，域名 `www4399.sbs`，业务容器名为 `frontiercloud-staging-web-1`。在主机上以 root 执行下列命令即可查看管理登录 Key，无需切换目录：

```bash
docker exec frontiercloud-staging-web-1 cat /run/frontiercloud-secrets/admin_key
```

在 `https://www4399.sbs/api/v1/media/admin/` 登录时使用这个 `admin_key`。普通 Karaoke 用户使用各自账号密码，不使用 Admin Key。重建 Web 容器后仍读取持久卷中的现有密钥；`docker logs <web容器> | grep token` 没有输出不表示密钥不存在。

各份密钥的用途和容器内路径如下；查看文字文件时，把上述命令中的文件名换成对应名称即可：

| 文件或路径 | 用途 |
|---|---|
| `/run/frontiercloud-secrets/admin_key` | 管理后台长期登录 Key。 |
| `/run/frontiercloud-secrets/metrics_token` | `/metrics` 指标访问令牌，不是管理登录 Key。 |
| `/run/frontiercloud-secrets/mysql_password` | MySQL 应用用户密码；SQLite 部署也可能保留初始化文件，但不使用它连接 SQLite。 |
| `/run/frontiercloud-secrets/mysql_root_password` | MySQL root 密码；同样不是管理登录 Key。 |
| `/run/frontiercloud-secrets/node-vault.key` | 解封节点身份和持久凭据的密钥；节点签名私钥本身加密保存在数据库中。 |
| `/app/data/media-keys/media-premaster.key` | 浏览器媒体加密的持久预主密钥，原文件为 32 字节二进制；不是登录 Key或临时浏览器会话密钥。 |

如需一次查看上述五份**文字文件**，在自己的管理终端执行：

```bash
docker exec frontiercloud-staging-web-1 sh -c '
for name in admin_key metrics_token mysql_password mysql_root_password node-vault.key; do
  printf "\n%s:\n" "$name"
  cat "/run/frontiercloud-secrets/$name"
  printf "\n"
done'
```

二进制媒体预主密钥如需文本查看，用 Base64 编码显示，不要直接 `cat`：

```bash
docker exec frontiercloud-staging-web-1 base64 /app/data/media-keys/media-premaster.key
```

这个输出只是原始二进制的文本表示，不能把 Base64 文本直接写回密钥文件。`node-vault.key` 与媒体预主密钥均是恢复材料；替换它们不能作为更改管理登录 Key 的方式。浏览器临时密钥由授权接口签发，不对应另一个可供 `cat` 的持久文件。

预发布使用独立的 Compose 项目、环境文件和配置文件。在 `/root` 或已退休部署目录中直接运行 `docker compose exec web ...` 会报 `no configuration file provided`。完整形式在任意目录都可用：

```bash
docker compose \
  --env-file /opt/frontiercloud-staging/.env \
  -p frontiercloud-staging \
  -f /opt/frontiercloud-staging/repo/docker-compose.yaml \
  exec -T web cat /run/frontiercloud-secrets/admin_key
```

主机上的对应位置为：

- 文字密钥卷：`frontiercloud-staging_runtime_secrets`，当前挂载源为 `/var/lib/docker/volumes/frontiercloud-staging_runtime_secrets/_data`。
- 媒体预主密钥：`/opt/frontiercloud-staging/data/media-keys/media-premaster.key`。
- CD 事件签名密钥：`/etc/frontiercloud-staging-trigger/secret`，不在 Web 密钥卷中，也不用于管理登录；对应 GitHub `STAGING_CD_SECRET`，与媒体密钥独立。

RN 上的手工 Nginx 重建还须加入 `-f /opt/frontiercloud-staging/compose.cargo-acme.yaml`，保留共机 Cargo 域名的 ACME-only 验证入口；现有密钥查看 exec 命令不重建容器。详情见 [[RN 预发布 CD|Staging-CD]]。

其他部署须使用自己的项目和容器，不能套用预发布卷。查看无需重新初始化密钥或删除卷；实际密钥值不要粘贴到公开 Wiki、Issue 或日志。

存储端使用独立的 `docker-compose.storage.yaml`，模式名是 `only_stroge`。仅一个 Go HTTPS 容器常驻，两个初始化容器结束后退出。不部署数据库容器、Redis、Nginx、播放器、Admin GUI 或升级器。

参考 [.env.storage.example](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/.env.storage.example) 与[存储部署契约](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/storage-appliance.md)。提供证书域名和高位端口（默认 8443）；禁止存储业务长期占用 80/443；可选证书服务只在 HTTP-01 验证时临时监听 80。生成配对包后五分钟内在主节点导入。

高级固定版本部署助手先按指定完整 SHA 查询公开 GHCR 镜像，验证 manifest digest、平台、来源及运行标签，使用不可变 digest 拉取，再 `--no-build` 启动。只有明确确认该版本不存在时才回退到指定提交的 Git archive 本地构建；网络错误、认证失败或完整性错误不可冒充不存在。不得将未提交代码贴上已发布 SHA。版本与验收边界见 [[公开镜像交付|Runtime-Image-Delivery]]。

本次修复： [PR #7](https://github.com/wongyiuming/FrontierCloud-Gin/pull/7)，dev `ba3c9ed25864df04217edc438dbd9fa7d0e0c935`。开发机实际五参数 HTTPS、真实 Compose 默认值/空值/精确版本与 SQLite/MySQL 配置回归通过；[源码 CI](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/38104312800)、[正常镜像发布与事件 CD](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/38104327778) 均通过。RN 三份运行镜像及 current/target/updater runtime 已匹配该 dev 提交，就绪检查 200；生产存储容器保持原 ID 且健康。PR #7 现已合并为 main `3c998bc112db2a3ba3f69b360d8a02cf57a0ec37`；[main 发布及 publish-latest](https://github.com/wongyiuming/FrontierCloud-Gin/actions/runs/38104916192) 全部成功，三个默认标签的独立匿名来源和 digest 检查通过。main/dev 已同步该合并提交。

## 已迁移生产主节点的目录（2026-10-11）

生产主节点已按操作者授权完成首次 schema 2 → 3 维护期迁移，实际 Web、Updater、Nginx 固定到已发布 main `3c998bc112db2a3ba3f69b360d8a02cf57a0ec37`。这是首次迁移，不能由旧 schema-2 升级器直接完成；`building/image-proof` 会拒绝 schema-3 镜像，并保留维护状态。schema-2 回退需要完整冷恢复，不能仅切换旧镜像。

唯一业务源码与当前配置为 `/root/FrontierCloud-Gin`、`/root/FrontierCloud-Gin/.env`；持久数据为 `/opt/frontiercloud/data`，ACME 验证目录为 `/opt/frontiercloud/acme`，生产保留配置为 `/opt/frontiercloud/production.compose.json`。旧 `FrontierCloud`、`FrontierCloud-gin` 源码及历史迁移根目录在完整异机冷备份与业务、文件校验通过后清理。不要把持久数据当成源码删除。

当前 `.env` 保留五项 TLS 设置，以及四项现有环境必须的覆盖：`COMPOSE_PROJECT_NAME` 保留原项目/卷，`DATA_DIRECTORY` 指向原数据的新位置，`COMPOSE_FILE` 保留容器名、资源限制、现有卷和网络，`FRONTIERCLOUD_REVISION` 固定已验证发布版本。数据库、Redis、端口、发布分支等采用项目默认值。五参数基线适用于新装，不代表迁移现有部署时可以丢弃这些绑定。

在唯一源码目录执行 `docker compose up -d --wait`。通过 Admin 更新后，手工重建前仍须核对实际运行版本及固定版本，避免旧固定值覆盖新容器。生产证书续期已通过 webroot 模拟验证，部署钩子重启当前 Nginx 容器加载证书，保持运行镜像与挂载配置。

## 业务产品与用户 CD 的边界

业务产品组件必须由 Docker/Compose 构建和运行，不能安装宿主业务服务、账户或二进制。用户自己接入的 CI/CD 属于外部运维集成，不是业务组件，可以使用 systemd；本团队在预发布环境同时承担开发者与部署用户角色。当前预发布 CD 接收器保持已有用户运维方式，不因业务证书容器化而迁移。业务 GUI 不控制用户的 systemd。

## 待发布：Compose 存储证书服务

证书控制全部由 Docker/Compose 构建和运行。旧宿主机二进制、systemd、sysusers 方案已撤回；不要照旧版本安装宿主服务或账户。证书容器复用同一已审核精确 Web 镜像及 Dockerfile，不另下载组件，不接入 Docker socket、宿主 PID 或服务管理器。

准备已审核的精确镜像后，将 `docker-compose.storage-certificate.yaml` 加入已有 `docker-compose.storage.yaml`，执行 `up -d --no-build`。同一 Compose 构建定义包含退出式 `certificate-init` 与 `certificate-agent`；初始化只处理三个明确挂载的卷根目录。保留现有数据、秘密、启动证书和身份，不执行 `down -v`。

证书服务使用只读 rootfs、no-new-privileges、0.05 CPU、128 MiB、无 swap、24 PIDs。默认 Linux host-network、仅 NET_BIND_SERVICE，不设置长期占用 80 的 Docker 端口映射。共享 webroot overlay 改为桥接网络并移除该能力。容器 UID 0 / GID 10001 不需要注册宿主账户。证书状态、控制 socket 和公共验证令牌使用三个独立的项目级 Docker 卷；卷在容器重建后保留，Web 的原有只读挂载仍能连接新 socket。Web 仅能读取组权限 0750/0640 的 TLS 对，ACME 账户、任务日志和锁保持 0600 私有权限。

共享主机已有 HTTP 服务时，先确认固定存储域名的 `/.well-known/acme-challenge/` 已公开提供访问，再通过 `docker-compose.storage-certificate-webroot.yaml` 显式绑定该验证目录（设置 `STORAGE_CERTIFICATE_HTTP01_DIRECTORY`）；它只写公共令牌，不改其他域名的路由、私钥或服务。该模式不新增监听，RN 共享的预发布 80/443 可以继续运行。

独立 Linux 主机无既有 HTTP 入口时，基础 certificate Compose 默认临时模式；`docker-compose.storage-certificate-temporary.yaml` 可显式重新选择该模式。它只共享网络命名空间并增加 NET_BIND_SERVICE，不共享宿主进程或 Docker 控制。Go 服务只在验证期间绑定 80，成功、失败、取消或容器退出后释放；空闲时不占用 80。若已有服务占用 80，返回冲突并保留现有证书，不停止该服务。

主节点 Nodes 可显式查询、申请/续期和开关自动续期。自动续期默认关闭，每六小时检查，剩余不超过 30 天才续期；每主机一个任务，三分钟超时，失败重试至少间隔一小时。新证书原子发布并热加载；旧有效证书在申请失败时保留。证书控制故障不影响媒体、HTTPS 就绪或心跳。初次配对仍须有有效受信任的启动证书，不能关闭 TLS 验证。

只有有效存储关系和认证 Admin/CSRF 可以操作，网络请求不能指定域名、CA、目录或命令。公开 CA 实际签发仍须目标 DNS、防火墙和验证入口可用。完整配置、失败代码及恢复边界见[证书控制契约](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/docs/storage-certificate-control.md)。

[PR #9](https://github.com/wongyiuming/FrontierCloud-Gin/pull/9) 正在验收最终候选 `6128912`；旧 `3049be8` 的宿主机服务验收不能作为新方案发布证据。新的精确源码、容器重建/权限/TLS/临时端口、完整五节点矩阵、Chromium 与正常预发布 CD 证据将在全部通过后更新。
