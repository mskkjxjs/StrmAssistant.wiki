### 用途

1. 多线程生成章节图，视频预览缩略图`BIF`，解锁支持Strm，与媒体信息持久化的`JSON`文件搭配可实现恢复。
2. [PRO]支持后处理，确保图像比例最佳，比如21:9的视频，章节图或BIF自动调整为16:9
3. [PRO]自定义ffmpeg可用于DV P5章节图和BIF，解决图像发绿的问题
4. [PRO]自定义ffmpeg支持提取ISO章节图（不含BIF）

![image](https://github.com/user-attachments/assets/e551de22-332f-4d96-84af-2c47a370b07f)

### 生成

1. 媒体库设置上启用视频预览缩略图，选择"作为计划任务"，不要选"作为计划任务及添加媒体时"，避免原生的计划任务启动。

**注意**：对于Emby 4.9，请勿取消此设置"为不包含内嵌章节信息的视频生成章节"，否则没有章节的视频就无法生成章节图或BIF

![image](https://github.com/user-attachments/assets/17abe011-f9b4-4bb7-801b-fa959ed2e6b69)

2. 首先扫出媒体信息，然后运行以下图示的由插件提供的计划任务，即可多线程生成章节图或视频预览缩略图`BIF`

![image](https://github.com/user-attachments/assets/91e6f8c3-aaaa-4c41-be36-010c0ddb3fb7)

### 恢复

1. 对于现有的`BIF`文件，只需和Strm文件放在同目录，提取媒体信息的同时即会被识别导入
2. 若已有`JSON`文件，把`BIF`文件和Strm文件放在同目录，当恢复`JSON`时，`BIF`也会被一并导入
3. 若已有媒体信息，然后再把`BIF`文件放入Strm文件同目录，运行以上的计划任务时，会优先恢复已存在的`BIF`文件，没有才会去生成
4. 也支持非Strm，`BIF`文件与媒体文件存于同目录即可

### 黑名单

1. [PRO]编辑元数据添加`videothumbnail-exclude`标签，排除当前以及从属视频（即黑名单）

![image](https://github.com/user-attachments/assets/0a5ab75e-bd96-45fa-b9a1-11156e5c67b1)

2. [PRO]支持基于关键字的黑名单，如有需要可手工修改插件目录的配置文件`configurations/Strm Assistant_MediaInfoExtractOptions.json`中的配置项`"VideoThumbnailExcludeKeywords": ""`为`"VideoThumbnailExcludeKeywords": "trailer,sample"`（此为示例）来启用，重启Emby生效。

3. 由于ts/m2ts的特殊性，机能较弱的主机视频截图可能会扫很久并失败，如有需要可手工修改插件目录的配置文件`configurations/Strm Assistant_MediaInfoExtractOptions.json`中的配置项`"VideoThumbnailExcludeMediaContainers": ""`为`"VideoThumbnailExcludeMediaContainers": "MpegTs,Ts,M2Ts"`来排除，重启Emby生效。[PRO]如果要排除ISO原盘提取章节图，则填写`Iso`

### 超时

[PRO]章节图和BIF的默认超时时间分别为10分钟和30分钟，如有需要可手工修改插件目录的配置文件`configurations/Strm Assistant_MediaInfoExtractOptions.json`中的配置项`"ImageExtractionTimeoutMultiplier": 2.0`调整超时倍率，默认值为2.0。倍率支持1.0至10.0范围内的数值，重启Emby生效。注意：超时太大会造成任务拥塞。

### 效果

![image](https://github.com/user-attachments/assets/9a1f5826-72f6-4a27-938c-a3533842e7c2)
![image](https://github.com/user-attachments/assets/93f60095-ba73-4913-96d1-30ae808ec7ff)
