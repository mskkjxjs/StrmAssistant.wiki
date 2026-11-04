### 用途

1. 多线程视频截图，解锁支持Strm，跳过内嵌封面
2. 支持自定义视频截图位置，基于时长的百分比
3. 附带解锁支持提取Strm音乐的内嵌封面
4. [PRO]支持后处理，电影或家庭视频截图时，自动生成16:9的fanart（背景图/壁纸），用于横屏展示
5. [PRO]支持后处理，确保图像比例最佳（横屏16:9 / 竖屏2:3），比如21:9的剧集视频，截图自动调整为16:9
6. [PRO]支持后处理，强制海报为竖图，比如横屏视频，强制截图比例为2:3，作为竖图海报
7. [PRO]自定义ffmpeg可用于DV P5视频截图，解决截图发绿的问题
8. [PRO]自定义ffmpeg支持ISO视频截图

![image](https://github.com/user-attachments/assets/92affe73-8507-4522-b14b-44a45b953325)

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
2. 由于ts/m2ts的特殊性，机能较弱的主机视频截图可能会扫很久并失败，如有需要可手工修改插件目录的配置文件`configurations/Strm Assistant_MediaInfoExtractOptions.json`中的配置项`"ImageCaptureExcludeMediaContainers": ""`为`"ImageCaptureExcludeMediaContainers": "MpegTs,Ts,M2Ts"`来排除，重启Emby生效。[PRO]如果要排除ISO原盘视频截图，则填写`Iso`
3. [PRO]单个ffmpeg截图任务默认超时时间为120秒，主线程数每多一个，每个任务增加10秒超时。如有需要可手工修改插件目录的配置文件`configurations/Strm Assistant_MediaInfoExtractOptions.json`中的配置项`"ImageExtractionTimeoutMultiplier": 2.0`调整超时倍率，默认值为2.0（因为原生默认超时为60秒）。倍率支持1.0至10.0范围内的数值，重启Emby生效。注意：超时太大会造成任务拥塞。

### Dolby Vision

1. 从 https://github.com/sjtuross/StrmAssistant.Releases/tree/main/static-ffmpeg 下载对应平台的静态版ffmpeg
2. 媒体信息提取的设置页中选择该ffmpeg，点击保存后插件会做自检，看到`Custom ffmpeg supports vulkan+libplacebo: True`代表自检通过。

![image](https://github.com/user-attachments/assets/18804ac4-9785-4cc0-bd5d-fb4a7f2948c3)

```
2026-03-24 12:11:31.811 Info Strm Assistant: Custom ffmpeg supports bluray input protocol: True
2026-03-24 12:11:31.811 Info Strm Assistant: Custom ffmpeg supports smb input protocol: False
2026-03-24 12:11:31.811 Info Strm Assistant: Custom ffmpeg supports vulkan+libplacebo: True
2026-03-24 12:11:31.811 Info Strm Assistant: Custom ffmpeg uses rffmpeg backend: False
```

3. 对于docker，需使用基于`linuxserver/emby`构建的自定义镜像 [https://hub.docker.com/r/sjtuross/emby-vulkan](https://hub.docker.com/r/sjtuross/emby-vulkan)，不支持官方镜像。

<details>
<summary>点击查看示例docker compose</summary>

```
services:
  emby:
    image: sjtuross/emby-vulkan:latest
    container_name: emby
    hostname: emby
    restart: unless-stopped
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Shanghai
      - VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/lvp_icd.x86_64.json
    volumes:
      - ./config:/config
      - ./media:/media
    network_mode: bridge
    ports:
      - 8096:8096
```

</details>

### 效果

1. 之前有些片子截不出来或者截出广告是因为Emby优先导出内嵌图片造成的。插件魔改跳过了内嵌图片，速度反而更快。效果如图。

**注意**：如果是自制的视频，有使用内嵌元信息和图片的需求，启用如下的媒体库设置即可。无此需求的，请务必关闭。

![image](https://github.com/user-attachments/assets/944ce73c-bcc8-4b10-aa25-24c179aadd9c)

<img width="446" alt="2A" src="https://github.com/user-attachments/assets/5442518c-c082-451b-a70b-9c898bf5e7f8">
<img width="465" alt="2B" src="https://github.com/user-attachments/assets/b94344c9-2459-479e-8e2e-9e80991176ec">

<img width="503" alt="1A" src="https://github.com/user-attachments/assets/b3014c5a-d960-462a-80ed-94073c524f0e">
<img width="522" alt="1B" src="https://github.com/user-attachments/assets/e339caa3-ebc7-4f0a-9ea2-c5744ffb41d3">

2. 自定义视频截图位置从10改为50后，避免截到片头固定画面

![image](https://github.com/user-attachments/assets/2cf4c244-69c6-47ad-9faf-ede8106974c0)
![image](https://github.com/user-attachments/assets/2401fdd6-9574-405e-b055-1143d095f515)

3. 电影或家庭视频截图时，自动生成16:9的背景图（壁纸），用于横屏展示

![image](https://github.com/user-attachments/assets/8c709cc8-703c-4dd1-b482-df84d5833a72)
