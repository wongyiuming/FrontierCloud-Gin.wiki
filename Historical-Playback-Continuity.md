# 历史快照：Playback-Continuity

> 以下原文来自 Wiki 提交 `5424069cbf2e5ca8f355e7383462fd4741beafa3`，保留当时内容。
> 原文中的“当前”、待发布、updater、CD 或命令只描述当时，不是现行操作。
> 现行说明见 [[Playback-Continuity]]。

# 播放连续性

MP3 使用单一 MediaSource / SourceBuffer 序列，按播放时钟维护有界缓冲，Range 用于超出已有缓冲的定位。遇到临时网络中断保持当前位置等待，静默续读，不把中断误判为完整曲目结束，也不自动跳曲。

固定曲目触发问题通常是相同字节/码率/边界与共同代码路径的组合，而非按歌曲名称编写函数。排障需关联实际请求、字节偏移、重试、时间戳与播放器状态。

当前播放策略没有因存储部署模式改变。[架构契约](https://github.com/wongyiuming/FrontierCloud-Gin/blob/dev/ARCHITECTURE.md)与源码测试是权威；本轮没有自动操作生产播放器。
