### 用途

1. 多线程视频截图，解锁支持Strm，跳过内嵌封面
2. 支持自定义视频截图位置，基于时长的百分比
3. 附带解锁支持提取Strm音乐的内嵌封面
4. [PRO]支持后处理，电影或家庭视频截图时，自动生成16:9的背景图（壁纸），用于横屏展示
5. [PRO]支持后处理，确保集图像比例为16:9，比如21:9的剧集视频，截图自动调整为16:9
6. [PRO]自定义ffmpeg可用于DV P5视频截图，解决截图发绿的问题

![image](https://github.com/user-attachments/assets/e551de22-332f-4d96-84af-2c47a370b07f)

### 说明

1. 媒体库设置上启用`Image Capture`，提取媒体信息的计划任务或追更模式会查找缺失封面元数据的视频，然后多线程提交任务给Emby批量做视频截图，截图处理逻辑完全是Emby原生。

![image](https://github.com/user-attachments/assets/b7038ef3-27f0-430b-8ea0-b46c7cbd463e)

![image](https://github.com/user-attachments/assets/b10e9a3f-87c9-4b12-bbf7-076c4faea82d)

2. 附带解锁支持提取Strm音乐的内嵌封面，媒体库设置上启用`Embedded Images`

![image](https://github.com/user-attachments/assets/9f81ad48-0832-4bd4-8d9d-0665fd412fce)

3. 临时开启独占模式可选功能控制`尽可能全放行`，可实现单独为某剧集截图。刷新媒体元数据选择替换现有图像即可。

4. 自动生成16:9的背景图（壁纸）适用于电影类型，家庭视频等主海报的后处理，剧集的集海报不会处理。

小知识：Emby的视频截图是在选中的某一秒内截取24帧，然后挑选最静态的一张图片，所以看上去像照片特写。而mp的ffmpeg插件和tmm都是直接截某一帧，不少是动态模糊的，效果不够生动。

### 注意

1. 主线程数修改后需重启Emby才会对FFmpeg生效
2. 默认不对ts/m2ts做视频截图，因为网盘场景可能会扫很久并失败，如有需要可手工修改插件目录的配置文件`configuration\Strm Assistant_MediaInfoExtractOptions.json`中的配置项`"ImageCaptureExcludeMediaContainers": "MpegTs,Ts,M2Ts"`为`"ImageCaptureExcludeMediaContainers": ""`来启用并重启Emby生效。
3. 单个ffmpeg截图任务默认超时时间为60秒，主线程数每多一个，每个任务增加5秒超时。如有需要可手工修改系统配置文件`config/system.xml`中的配置项`"ImageExtractionTimeoutMs": 0`（0代表默认60000毫秒），重启Emby生效。注意：超时太大会造成任务拥塞。

### Dolby Vision

1. 需要GPU，支持win，不支持mac和arm64，实验性支持linux，但因技术原因需以下额外步骤，暂不支持docker，且仅支持glibc的系统比如Ubuntu/Debian
2. 提供一个自定义的ffmpeg且启用了`--enable-vulkan --enable-libplacebo`编译选项，可通过运行`ffmpeg -version`来确认。通用静态版可从 https://github.com/sjtuross/StrmAssistant.Releases/tree/main/static-ffmpeg 下载，出处来自 https://github.com/BtbN/FFmpeg-Builds
3. 媒体信息提取的设置页中选择该ffmpeg，点击保存后会自动做可用性验证，成功或失败都可从Emby日志中查看具体信息。此自定义ffmpeg仅用于DV P5视频截图，其他类型的视频以及Emby自身功能还是使用原生自带的ffmpeg，不会有任何副作用。

![image](https://github.com/user-attachments/assets/e3c5c65d-2594-47ab-9feb-15e9c2cf63b0)

<details>
<summary>点击查看linux的额外步骤</summary>

1. 修改插件目录的配置文件`configuration\Strm Assistant_MediaInfoExtractOptions.json`中的配置项`"ImageCaptureMesaVulkan": true`来启用
2. 安装mesa vulkan驱动：`sudo apt-get install mesa-vulkan-drivers vulkan-tools`，完成后可运行`vulkaninfo | head`来确认
3. 通过deb方式安装Emby后，需修改运行用户为"UID大于等于1000"的用户，默认的emby用户UID为999，以下为相关命令和修改内容，替换testuser为你自己的用户名。

```
id testuser
sudo systemctl stop emby-server
sudo systemctl edit emby-server.service
sudo systemctl daemon-reload
sudo chown -R testuser:testuser /var/lib/emby
sudo systemctl restart emby-server
```

```
[Service]
User=testuser
Group=testuser
```

4. 媒体信息提取的设置页中选择自定义ffmpeg，点击保存后插件会自动做可用性验证，以下为成功的日志，成功或失败都可从Emby日志中查看。

```
Input #0, lavfi, from 'color=c=black:s=16x16:d=1':
  Duration: N/A, start: 0.000000, bitrate: N/A
  Stream #0:0: Video: wrapped_avframe, yuv420p, 16x16 [SAR 1:1 DAR 1:1], 25 fps, 25 tbr, 25 tbn
Stream mapping:
  Stream #0:0 -> #0:0 (wrapped_avframe (native) -> wrapped_avframe (native))
Press [q] to stop, [?] for help
Output #0, null, to 'pipe:':
  Metadata:
    encoder         : Lavf61.7.100
  Stream #0:0: Video: wrapped_avframe, yuv420p(progressive), 16x16 [SAR 1:1 DAR 1:1], q=2-31, 200 kb/s, 25 fps, 25 tbn
      Metadata:
        encoder         : Lavc61.19.101 wrapped_avframe
[out#0/null @ 0x5b5b3bcaa480] video:11KiB audio:0KiB subtitle:0KiB other streams:0KiB global headers:0KiB muxing overhead: unknown
frame=   25 fps=0.0 q=-0.0 Lsize=N/A time=00:00:01.00 bitrate=N/A speed=1.47x
```

</details>

### 效果

1. 之前有些片子截不出来或者截出广告是因为Emby优先导出内嵌图片造成的。插件魔改跳过了内嵌图片，速度反而更快。效果如图。

<img width="557" alt="2A" src="https://github.com/user-attachments/assets/5442518c-c082-451b-a70b-9c898bf5e7f8">
<img width="581" alt="2B" src="https://github.com/user-attachments/assets/b94344c9-2459-479e-8e2e-9e80991176ec">

<img width="629" alt="1A" src="https://github.com/user-attachments/assets/b3014c5a-d960-462a-80ed-94073c524f0e">
<img width="652" alt="1B" src="https://github.com/user-attachments/assets/e339caa3-ebc7-4f0a-9ea2-c5744ffb41d3">

2. 自定义视频截图位置从10改为50后，避免截到片头固定画面

![image](https://github.com/user-attachments/assets/2cf4c244-69c6-47ad-9faf-ede8106974c0)
![image](https://github.com/user-attachments/assets/2401fdd6-9574-405e-b055-1143d095f515)

3. 电影或家庭视频截图时，自动生成16:9的背景图（壁纸），用于横屏展示

![image](https://github.com/user-attachments/assets/8c709cc8-703c-4dd1-b482-df84d5833a72)
