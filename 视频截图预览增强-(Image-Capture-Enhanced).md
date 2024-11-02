### 用途

魔改支持Strm视频截图，视频预览缩略图`BIF`，跳过内嵌封面。

### 视频截图

媒体库设置上启用`Image Capture`，提取媒体信息的任务就会查找缺失封面元数据的视频，然后多线程提交任务给Emby做视频截图，截图处理逻辑完全是Emby原生。

小知识：Emby的视频截图是在选中的某一秒内截取24帧，然后挑选最静态的一张图片，所以看上去像照片特写。而mp的ffmpeg插件和tmm都是直接截某一帧，不少是动态模糊的，效果不够生动。

### 视频预览缩略图

媒体库设置上启用视频预览缩略图，首先扫出媒体信息，然后运行原生的计划任务即可。对于现有的`BIF`文件，需和Strm文件放在同目录，提取媒体信息后即会识别。如果在放入`BIF`之前已提取过媒体信息，需要清除后重扫，以提取章节信息存入数据库后才能正确识别`BIF`。

![image](https://github.com/user-attachments/assets/4a041b08-c6db-4562-ae14-4301f2f18459)

![image](https://github.com/user-attachments/assets/c80d9af5-a3ff-45ac-af56-fc1efd2c25f1)

### 注意

1. Strm视频截图和视频预览缩略图是一个魔改功能
2. 暂不支持ARM平台，多线程视频截图不支持ARM平台，等待上游魔改平台支持 https://github.com/MonoMod/MonoMod/issues/90
3. 线程数修改后需重启Emby才能对视频截图FFmpeg生效

### 效果

之前有些片子截不出来或者截出广告是因为Emby优先导出内嵌图片造成的。插件魔改跳过了内嵌图片，速度反而更快。效果如图。

<img width="557" alt="2A" src="https://github.com/user-attachments/assets/5442518c-c082-451b-a70b-9c898bf5e7f8">
<img width="581" alt="2B" src="https://github.com/user-attachments/assets/b94344c9-2459-479e-8e2e-9e80991176ec">

<img width="629" alt="1A" src="https://github.com/user-attachments/assets/b3014c5a-d960-462a-80ed-94073c524f0e">
<img width="652" alt="1B" src="https://github.com/user-attachments/assets/e339caa3-ebc7-4f0a-9ea2-c5744ffb41d3">

**视频预览缩略图`BIF`**

![image](https://github.com/user-attachments/assets/9a1f5826-72f6-4a27-938c-a3533842e7c2)
![image](https://github.com/user-attachments/assets/93f60095-ba73-4913-96d1-30ae808ec7ff)

### Image capture enhanced

Support image capture for Strm. Skip embedded image for both Strm and Non-Strm videos.

Enable `Image Capture` in library settings. For videos without primary image, MediaInfo Extract will submit multi-thread tasks to Emby to capture images.
