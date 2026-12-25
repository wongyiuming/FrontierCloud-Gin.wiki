# 节点角色与数据归属

Master 管理业务目录、账户、歌词关系和审计记录。每个媒体对象只有一个存储归属。备份供恢复使用，不会自动接管播放。

## 存储节点接入

1. 按[[安装与配置|Deployment-and-Configuration]]启动 Direct 或 Relay。确认证书和对外地址匹配，Relay 的地址需包含配置端口。
2. 在未配对的存储节点用[[常用命令|Command-Reference]]生成配对包，五分钟内在主站完成配对。启用存储，分配容量。
3. 管理员上传时明确选择可写成员，歌词选择 Master。核实目标归属，再用普通访客验证播放和拖动进度。

## 节点失联与退役

Direct 由浏览器按授权直读，Relay 由 Master 转发。读取失败时保留既定传输策略和对象归属。先恢复原有链路，再核对传输、证书和健康状态。不要通过手工修改数据库或挪动文件更换归属。

退役前在节点管理中展开检查结果，核对身份、资源、任务和残留数据。退役会撤销业务凭据并保留历史，容器和磁盘需单独管理。持久字段 `Follower` 和 `only_stroge` 仍有兼容用途。

[存储节点说明](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/storage-appliance.md) · [安全退役流程](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/node-safe-retirement.md)