### 功能

1. [PRO]支持提取ISO和BDMV的媒体信息，可记录播放进度，为各播放器提供更丰富的信息
2. [PRO]支持为ISO和BDMV从MLPS提取音轨语言，字幕语言以及章节
3. [PRO]支持检测双层杜比P7原盘，正确显示增强层媒体信息
4. [PRO]支持本地路径，http链接、smb链接
5. [PRO]自定义ffmpeg支持ISO视频截图和章节图
6. [PRO]支持DVD ISO且自动识别ISO是DVD还是蓝光

**注意**：对于http链接的iso的识别，要求链接末尾为`.iso`或者末段含`.iso.`或者strm文件名后缀为`.iso.strm`

### 设置

1. 从 https://github.com/sjtuross/StrmAssistant.Releases/tree/main/static-ffprobe 下载对应平台的静态版ffprobe

2. ffprobe放入`Emby配置目录/config/bin`目录中（bin目录自己创建）并赋予可执行权限（建议755）

3. 媒体信息提取的设置页中选择该ffprobe，然后保存。此自定义ffprobe仅用于提取ISO的媒体信息，其他类型的媒体以及Emby自身还是使用原生自带的ffprobe，不会有任何副作用。

![image](https://github.com/user-attachments/assets/bf71a655-f0a1-4bb7-8997-47e90338af38)

4. 自定义ffmpeg用于ISO视频截图和章节图，下图为原盘章节图。具体要求参考[视频截图增强 (Image Capture)](视频截图增强-(Image-Capture))的Dobly Vision部分。

![image](https://github.com/user-attachments/assets/8434fa91-1667-4779-9904-c217b91af517)

5. 自定义ffprobe还可用于处理如下smb协议的链接，但需使用外置节点的方案，具体参考[分布式媒体信息提取 (Distributed Extract)](分布式媒体信息提取-(Distributed-Extract))

`smb://user:password@192.168.1.202/media/movie/BDISO/绣春刀 (2014)/Brotherhood of Blades 2014 1080p BluRay AVC DTS-HD MA5.1-DIY@HDSky.iso`

### 补充说明

另外插件解决了此文中 https://post.smzdm.com/p/apvok92x/ 提到的无解的问题，支持从MLPS提取音轨语言和字幕语言

![image](https://github.com/user-attachments/assets/f8e6d527-9520-45f7-b103-3e3109beacda)

![image](https://github.com/user-attachments/assets/b4618258-f323-4498-a269-3467609f8c65)
