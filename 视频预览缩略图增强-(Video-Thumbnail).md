### 用途

多线程生成视频预览缩略图`BIF`，解锁支持Strm，与媒体信息持久化的`JSON`文件搭配可实现恢复。

![image](https://github.com/user-attachments/assets/8d07cffb-ca41-40f2-a0f7-0107b117b8d1)

### 生成

媒体库设置上启用视频预览缩略图，首先扫出媒体信息，然后运行以下图示的由插件提供的计划任务，可多线程生成视频预览缩略图`BIF`

![image](https://github.com/user-attachments/assets/26eabdec-9a74-459f-a3ed-04dc3b38f249)

![image](https://github.com/user-attachments/assets/91e6f8c3-aaaa-4c41-be36-010c0ddb3fb7)

### 恢复

1. 对于现有的`BIF`文件，只需和Strm文件放在同目录，提取媒体信息的同时即会被识别导入
2. 若已有`JSON`文件，把`BIF`文件和Strm文件放在同目录，当恢复`JSON`时，`BIF`也会被一并导入
3. 若已有媒体信息，然后再把`BIF`文件放入Strm文件同目录，运行以上的计划任务时，会优先恢复已存在的`BIF`文件，没有才会去生成
4. 也支持非Strm，`BIF`文件与媒体文件存于同目录即可

### 注意

1. 解锁Strm视频预览缩略图是一个魔改功能，暂不支持ARM平台
2. 主线程数修改后需重启Emby才会对FFmpeg生效
3. 默认不对ts/m2ts做视频截图，因为网盘场景可能会扫很久并失败，如有需要可手工修改插件目录的配置文件`configuration\Strm Assistant_MediaInfoExtractOptions.json`中的配置项`"VideoThumbnailExcludeMediaContainers": "MpegTs,Ts,M2Ts"`为`"VideoThumbnailExcludeMediaContainers": ""`来启用并重启Emby生效。

### 效果

![image](https://github.com/user-attachments/assets/9a1f5826-72f6-4a27-938c-a3533842e7c2)
![image](https://github.com/user-attachments/assets/93f60095-ba73-4913-96d1-30ae808ec7ff)
