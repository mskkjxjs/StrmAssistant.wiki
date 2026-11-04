### 用法说明

媒体信息提取可获得媒体文件的视频、音频和内嵌字幕的信息，有助于提高首次播放的起播速度，以及字幕选择。

当多线程读取存于网盘的媒体文件时，是复用`CD2`或`AList`或`Rclone`的QPS的，另外可以最大化CPU的利用率。

一般有两种用法:

1. 计划任务全扫选择范围内的媒体库，扫完就完事了，有媒体信息的不会重复扫。默认需要手工运行，可以自己添加计划运行的周期。
2. 另外一种是追更模式，电影洗版或者剧集有更新时会自动提取媒体信息，按需扫节省流量。

![image](https://github.com/user-attachments/assets/780fe246-6e1a-4b51-94b8-9736fbe89bad)

关于超时：

单个ffprobe任务默认超时时间为60秒，主线程数每多一个，每个任务增加5秒超时。如有需要可手工修改插件目录的配置文件`configurations/Strm Assistant_MediaInfoExtractOptions.json`中的配置项`"MediaInfoExtractionTimeoutMs": 60000`，重启Emby生效。注意：超时太大会造成任务拥塞。ISO提取若默认超时小于600秒，自动调整为600秒。

### 黑名单

1. [PRO]编辑元数据添加`mediainfo-exclude`标签，排除当前以及从属视频（即黑名单）

![image](https://github.com/user-attachments/assets/f9c8119a-e1c8-41d3-ba7d-2e373bf794fc)

2. [PRO]支持基于关键字的黑名单，如有需要可手工修改插件目录的配置文件`configurations/Strm Assistant_MediaInfoExtractOptions.json`中的配置项`"MediaInfoExcludeKeywords": ""`为`"MediaInfoExcludeKeywords": "trailer,sample"`（此为示例）来启用，重启Emby生效。

3. 由于ts/m2ts的特殊性，网盘场景可能会扫很久并失败，如有需要可手工修改插件目录的配置文件`configurations/Strm Assistant_MediaInfoExtractOptions.json`中的配置项`"MediaInfoExcludeMediaContainers": ""`为`"MediaInfoExcludeMediaContainers": "MpegTs,Ts,M2Ts"`来排除，重启Emby生效。另外，如果要排除ISO，则填`Iso,BlurayIso,DvdIso`，如果要排除AVI，则填`Avi`

### 独占模式

为了便于软链接和直连方案屏蔽`ffprobe`和`ffmpeg`，插件提供了独占模式。打开后，Emby入库或刷新元数据时会自动禁用`ffprobe`和`ffmpeg`，类似Strm的效果。然后通过本插件的计划任务或追更模式多线程提取媒体信息或视频截图。独占模式会给播放请求放行。

![image](https://github.com/user-attachments/assets/88b31904-5cb4-4f64-9668-5f589467d0b3)

如果同时搭配追更模式使用，相当于取代了Emby默认单线程入库流程为多线程。

另外，计划任务提取媒体信息时，单任务超时时间会自动用设置的线程数乘以Emby默认的60秒，避免多线程情况下单任务超时导致有些片扫不出来。

### 常见问题

对于本地路径的媒体，在真实提取之前会预先做目标文件的存在性校验，目的是尽快失败而不是等待ffprobe提取失败，因此会遇到这样的日志`MediaInfoExtract - Item skipped or non-existent`，这个日志一般会在以下情况出现：

1. strm的目标路径在docker中不可访问
    1. CD2/Alist/Rclone的真实媒体路径未映射
    2. 映射的路径与strm中的目标路径不匹配
    3. 因网盘工具更新重启导致Emby容器中掉挂载了
    4. strm的目标文件真的不存在，请检查网盘
2. 黑名单中排除的文件被跳过，比如ts/m2ts
3. 有群友反馈关闭cd2的"缓存持久化"功能后问题消失

### 补充说明

1. 为避免各种广告，电影和剧集视频内嵌的元信息会被自动清理。如果有使用内嵌元信息的需求，可手工修改配置文件`configurations/Strm Assistant_MediaInfoExtractOptions.json`中的配置项`"ClearEmbeddedMetadata": "false"`，重启Emby生效。

2. [PRO]支持HDR Vivid媒体信息识别，要求文件名含`HDRVivid`或`HDR Vivid`或`HDR.Vivid`（注意：非strm文件的内容），并且配置了自定义ffprobe，可从 https://github.com/sjtuross/StrmAssistant.Releases/tree/main/static-ffprobe 下载，如果不能满足文件命名的要求，也可按第3点的方法全局设置该静态版ffprobe

![image](https://github.com/user-attachments/assets/05d50769-ae10-4320-8a8c-440a01d4abd2)

3. 因Emby自带的ffprobe版本过老，某些媒体信息的细节未能识别，比如奈飞带Atmos的EAC3音轨，ISO/REMUX中的Dobly Atmos或DTS:X音轨，USAC编码的AAC音轨。可安装`Emby Diagnostics`插件，指定自定义的ffprobe，即可全局用于媒体信息提取。

![image](https://github.com/user-attachments/assets/76759448-5fd8-4026-afb4-53bd6c37edec)

![image](https://github.com/user-attachments/assets/1650abd9-3b32-44a7-af2b-1c037a535dd7)

![image](https://github.com/user-attachments/assets/b639a129-49ff-4881-b090-a98f6d0ddfd8)
![image](https://github.com/user-attachments/assets/cfb93d70-a7bc-4233-8530-570b184ab5f4)
