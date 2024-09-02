Strm Assistant尝试解决Strm使用过程中的一些痛点，让Strm更好用，也支持非Strm。

### 用途

1. 提高首次播放的起播速度
2. 解决可能的无进度条问题
3. 对缺失封面元数据的视频做视频截图
4. 基于播放行为探测片头片尾

### 安装

1. 下载 `StrmAssistant.dll` 放入配置目录中的 `plugins` 目录
2. 重启Emby
3. 至插件页面检查版本及设置

### 注意

如果有安装`InfuseSync`这个插件，建议删除。这个插件有线程安全的Bug，在某些CPU平台多线程提取媒体信息的时候会造成Emby崩溃，已知问题里有详细信息。其实现在Infuse连Emby都用直连模式了，这个插件没用了。

### Purpose

1. Improve initial playback start speed
2. Solve potential no progress bar issue
3. Capture image for video without poster
4. Playback behavior-based intro and credits detection

### Install

1. Download `StrmAssistant.dll` to the `plugins` folder
2. Restart Emby
3. Go to the Plugins page and check the plugin version and settings

### Note

Suggest removing `InfuseSync` plugin if installed. It might have thread-safe bug which could cause Emby to crash when media info extraction runs concurrently on some CPU platforms. For details, refer to known issue.
