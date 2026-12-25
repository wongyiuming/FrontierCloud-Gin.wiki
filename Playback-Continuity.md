# MP3 连续播放与故障恢复

兼容 MP3 共用一个音频元素、一个 MediaSource 和一个顺序追加的 SourceBuffer。跨曲时更新曲目和歌词。其他音频格式和视频受浏览器解码能力限制。

## 两种不同的缓存

- MSE 维持播放点附近的滚动缓冲，前后各约 30 秒。
- Service Worker 在内存中优先缓存当前歌曲的密文，再用余量预取下一首兼容歌曲。密文总量上限为 32 MiB，每块有效五分钟。超过这些条件只保证按需滚动读取，无法保证整首离线播放。工作线程重启会丢弃缓存。

## 遇到中断时

Master 按已确认的策略本地签发密钥信封和读取凭证，签发时不探测存储节点。即使签发成功，读取未缓存分片仍依赖该节点。Direct 保持直读，Relay 保持经 Master 转发。原链路中断后播放器重试，缓冲耗尽时可能暂停，恢复后继续。密文复用仍需有效授权和 GCM 校验。

排查时区分授权、分片下载、解密和媒体缓冲四个环节。用实际播放进度、跨曲和拖动结果验证恢复。快速切歌后应只听到新选择的曲目。

[连续播放契约](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/audio-continuous-stream.md) · [授权与解密](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dd7f781fb079f25f8af16789ba027f8d5dab224c/docs/browser-media-encryption.md)