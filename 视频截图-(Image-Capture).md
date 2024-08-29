### 用途

对缺失封面元数据的视频做视频截图，支持Strm/软链接/直连模式。

媒体库设置上打开Image Capture选项即可。本插件负责提交任务给Emby，截图处理逻辑完全是Emby原生。

### 注意

1. Strm视频截图是一个魔改功能
2. Strm视频截图不支持ARM平台，多线程视频截图不支持ARM平台，等待上游魔改平台支持 https://github.com/MonoMod/MonoMod/issues/90
3. 线程数修改后需要重启Emby才能对视频截图FFmpeg生效

### Enable image capture

1. Perform image capture for videos without primary image.
2. Support Strm and Non-Strm
