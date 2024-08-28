1. Strm视频截图不支持arm平台，多线程视频截图不支持arm平台，等待上游魔改平台支持 https://github.com/MonoMod/MonoMod/issues/90
2. 媒体库范围的路径判断基于StartsWith，当选择的媒体库路径为`/ABC`时，会同时包含路径为`/ABCD`的媒体库
3. 某些封装不规范或者损坏的视频Emby无法提取媒体信息，导致每次都会重复处理
4. 在某些CPU平台运行时，线程数过高会导致Emby重启
