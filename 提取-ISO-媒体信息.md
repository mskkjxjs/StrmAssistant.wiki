### 功能

1. [PRO]支持提取ISO和BDMV的媒体信息，可记录播放进度，为各播放器提供更丰富的信息
2. [PRO]支持为ISO和BDMV从MLPS提取音轨语言，字幕语言以及章节
3. [PRO]支持检测双层杜比P7原盘，正确显示增强层媒体信息
4. [PRO]自定义ffprobe可用于处理smb协议的链接
5. [PRO]自定义ffmpeg支持ISO视频截图和章节图

**注意**：支持本地或直连挂载以及本地路径形式的Strm，不支持http形式的目标为ISO的Strm

### 设置

#### Windows

仅提取媒体信息，则无需任何设置

#### Linux & macOS

1. 需提供一个自定义的ffprobe且启用了`--enable-libbluray`编译选项，可通过运行`ffprobe -version`来确认。

    1. 通用静态版，适用于所有docker镜像，比如`emby/embyserver`, `linuxserver/emby`, `amilys/embyserver`，可从 https://github.com/sjtuross/StrmAssistant.Releases/tree/main/static-ffprobe 下载，出处来自 https://github.com/wader/static-ffmpeg

    2. 原生macOS可借用 [jellyfin-ffmpeg](https://github.com/jellyfin/jellyfin-ffmpeg/releases) 项目发布的二进制。Apple Silicon芯片下载解压`jellyfin-ffmpeg_7.1.1-6_portable_macarm64-gpl.tar.xz`获取ffprobe；Intel x64芯片下载解压`jellyfin-ffmpeg_7.1.1-6_portable_mac64-gpl.tar.xz`获取ffprobe

2. ffprobe放入Emby的`config/bin`目录中（bin目录自己创建）并赋予可执行权限（建议755）

3. 媒体信息提取的设置页中选择该ffprobe，然后保存。此自定义ffprobe仅用于提取ISO的媒体信息，其他类型的媒体以及Emby自身还是使用原生自带的ffprobe，不会有任何副作用。

![image](https://github.com/user-attachments/assets/bf71a655-f0a1-4bb7-8997-47e90338af38)

4. 自定义ffmpeg的设置要求类似，支持ISO视频截图和章节图（不含BIF，因资源消耗过大），下图为原盘章节图。

![image](https://github.com/user-attachments/assets/8434fa91-1667-4779-9904-c217b91af517)

### 补充说明

另外插件解决了此文中 https://post.smzdm.com/p/apvok92x/ 提到的无解的问题，支持从MLPS提取音轨语言和字幕语言

![image](https://github.com/user-attachments/assets/f8e6d527-9520-45f7-b103-3e3109beacda)

![image](https://github.com/user-attachments/assets/b4618258-f323-4498-a269-3467609f8c65)

### SMB协议

自定义ffprobe还可用于处理如下smb协议的链接，但ffprobe需自编译，并启用了`--enable-libsmbclient`编译选项。另外也可采用外置节点的方案，具体参考[分布式媒体信息提取 (Distributed Extract)](分布式媒体信息提取-(Distributed-Extract))

`smb://user:password@192.168.1.202/media/moviepilot/movie/F1：狂飙飞车 (2025) {tmdb-911430}/F1：狂飙飞车.F1.The.Movie.2025.2160p.WEB-DL.DDP5.1.Atmos.H265.HDR.DV-DIY@HDSWEB.mkv`

<details>
<summary>点击查看ffprobe自编译</summary>

```
sudo apt update
sudo apt install -y build-essential git pkg-config yasm nasm libsmbclient-dev libbluray-dev
git clone --depth 1 --branch release/7.1 https://git.ffmpeg.org/ffmpeg.git
cd ffmpeg
./configure --enable-libsmbclient --enable-libbluray --enable-gpl --enable-version3
make -j$(nproc)
sudo make install
```

</details>

编译安装完成后，可运行`/usr/local/bin/ffprobe -hide_banner -protocols`确认支持的协议包含smb
