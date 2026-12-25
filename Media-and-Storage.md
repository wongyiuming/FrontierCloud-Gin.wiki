# 媒体上传、封面与缓存

管理员先选择可写成员。浏览器对文件分块加密，计算密文摘要并申请上传预留。Direct 将密文上传至指定存储节点，本机和 Relay 经 Master 接收。Master 确认归属节点的回执后才完成发布。上传中断时尽量保留页面，等待核实原任务和回执。仅凭连接中断不能判定上传失败或释放预留。

## 目录封面

可见的音乐目录卡片按需解析 MP3 内嵌封面。播放器显示文件名和目录标签，不请求封面或缩略图。标签文本不会更改媒体名称、归属或歌词关系。原始文件不转码，视频解码取决于浏览器支持。

## 缓存边界

- 版本化 Logo 的 HTTP 缓存期为一年，浏览器可能提前清理。旧明文封面接口使用五分钟私有缓存和 ETag 重验。
- 解密后的目录封面只存于页面内存。Service Worker 缓存经过认证的密文，总量最多 32 MiB，每块五分钟。工作线程重启会丢弃缓存。
- 再次使用密文仍需授权和 GCM 校验。超过预算时依靠滚动读取，详见[[连续播放|Playback-Continuity]]。

[中断恢复](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/upload-lifecycle.md) · [封面解析](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/music-metadata.md) · [浏览器媒体加密](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/browser-media-encryption.md)