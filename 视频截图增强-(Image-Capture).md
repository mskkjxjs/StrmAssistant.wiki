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
2. 默认不对ts/m2ts做视频截图，因为网盘场景可能会扫很久并失败，如有需要可手工修改插件目录的配置文件`configurations/Strm Assistant_MediaInfoExtractOptions.json`中的配置项`"ImageCaptureExcludeMediaContainers": "MpegTs,Ts,M2Ts"`为`"ImageCaptureExcludeMediaContainers": ""`来启用并重启Emby生效。[PRO]如果要排除ISO原盘视频截图，则填写`Iso`
3. 单个ffmpeg截图任务默认超时时间为120秒，主线程数每多一个，每个任务增加10秒超时。如有需要可手工修改系统配置文件`config/system.xml`中的配置项`"ImageExtractionTimeoutMs": 0`（0代表默认120000毫秒），重启Emby生效。注意：超时太大会造成任务拥塞。

### Dolby Vision

1. 实验性支持linux，不支持mac，但因技术原因需以下额外步骤，或者使用群友构建的Emby镜像 https://hub.docker.com/r/bxgms/emby-vulkan 且已内置可用的自定义ffmpeg
2. 提供一个自定义的ffmpeg且启用了`--enable-vulkan --enable-libplacebo`编译选项，可通过运行`ffmpeg -version`来确认。通用静态版可从 https://github.com/sjtuross/StrmAssistant.Releases/tree/main/static-ffmpeg 下载，出处来自 https://github.com/BtbN/FFmpeg-Builds
3. 媒体信息提取的设置页中选择该ffmpeg，点击保存后插件会做自检，看到`Custom ffmpeg supports vulkan+libplacebo: True`代表自检通过。

![image](https://github.com/user-attachments/assets/18804ac4-9785-4cc0-bd5d-fb4a7f2948c3)

```
2026-03-24 12:11:31.811 Info Strm Assistant: Custom ffmpeg supports bluray input protocol: True
2026-03-24 12:11:31.811 Info Strm Assistant: Custom ffmpeg supports smb input protocol: False
2026-03-24 12:11:31.811 Info Strm Assistant: Custom ffmpeg supports vulkan+libplacebo: True
2026-03-24 12:11:31.811 Info Strm Assistant: Custom ffmpeg uses rffmpeg backend: False
```

<details>
<summary>点击查看linux的额外步骤</summary>

1. 安装Mesa Vulkan驱动：`sudo apt-get install mesa-vulkan-drivers vulkan-tools`，完成后可运行`vulkaninfo | head`来确认。注意：测试成功的Mesa驱动版本号为23.2.1，高版本反而可能会有问题。
2. 如果选择自定义ffmpeg后验证失败，可尝试CPU模式，以下为相关命令和修改内容。

```
sudo systemctl stop emby-server
sudo systemctl edit emby-server.service
sudo systemctl daemon-reload
sudo systemctl restart emby-server
```

```
[Service]
Environment="VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/lvp_icd.x86_64.json"
```

3. docker可用linuxserver/emby镜像（因为是glibc的底层系统），添加以下环境变量。VK_ICD_FILENAMES可选，用途同上。

```
- DOCKER_MODS=linuxserver/mods:universal-package-install
- INSTALL_PACKAGES=mesa-vulkan-drivers|vulkan-tools
- VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/lvp_icd.x86_64.json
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
