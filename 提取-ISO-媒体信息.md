### 前置说明

Emby原生播放器不支持播放原盘，提取ISO的媒体信息仅仅是获取信息，实际用途有待发现。

**注意**：

1. 支持本地或直连挂载以及本地路径形式的Strm，不支持http形式的目标为ISO的Strm
2. 这是一个动态魔改功能，暂不支持ARM平台

### 设置说明

#### Windows

无需任何设置

#### Linux

1. 需提供一个自定义的ffprobe且启用了`--enable-libbluray`编译选项，可通过运行`ffprobe -version`来确认。比如可以借用 [jellyfin-ffmpeg](https://github.com/jellyfin/jellyfin-ffmpeg/releases) 项目发布的二进制，下载解压`jellyfin-ffmpeg_7.1.1-1_portable_linux64-gpl.tar.xz`获取ffprobe，然后放入Emby的`config/bin`目录中（bin目录自己创建）并赋予可执行权限（建议755）。

2. 插件媒体信息提取的设置页中选择该ffprobe，然后保存。此自定义ffprobe仅用于提取ISO的媒体信息，其他类型的媒体以及Emby自身还是使用原生自带的ffprobe，不会有任何副作用。

![image](https://github.com/user-attachments/assets/ef88ac88-6f07-4187-8284-758ab336bf10)

3. 按常规方式提取媒体信息即可
