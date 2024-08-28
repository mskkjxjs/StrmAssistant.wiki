1. 通过Emby即非本插件刷新元数据，会导致Strm已有的视频信息丢失，片头片尾标记失效。这属于Emby的已知问题或设计如此，以下帖子均反馈过此问题。

* https://emby.media/community/index.php?/topic/110725-manually-backup-and-restore-media-info-for-strm-files/
* https://emby.media/community/index.php?/topic/110525-plugin-chapter-editor-chapterapi/page/3/#comment-1166591

2. Strm视频截图不支持arm平台，多线程视频截图不支持arm平台，等待上游魔改平台支持 https://github.com/MonoMod/MonoMod/issues/90

3. 媒体库范围的路径判断基于StartsWith，当选择的媒体库路径为`/ABC`时，会同时包含路径为`/ABCD`的媒体库。

4. 某些封装不规范或者损坏的视频Emby无法提取媒体信息，这会导致计划任务重复处理。

5. 在某些CPU平台运行时，线程数过高会导致Emby重启。
