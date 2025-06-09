### 问题

新上映的剧集大概率元数据不完整或者缩略图缺失，图片临时靠视频截图生成。过一段时间得手工刷新才能获取完整的元数据和图片。

### 解决

**注意**：刮削器API返回的数据相对于网站可能会有延迟，因此结果未必跟网站一致

1. 追更模式启用`剧集元数据刷新`，新入库的剧集触发刷新同季其他符合刷新范围的各集的元数据。新入库的以及需刷新的剧集的首播日期`Premiere Date`限制在90天内，此范围外的或者最后一集或者无首播日期的请使用计划任务。
2. 计划任务默认扫首播日期在365天内或无首播日期的剧集。
3. 媒体库设置不开刮削器仅nfo读写时，会自动使用tmdb获取元数据和图片。

![image](https://github.com/user-attachments/assets/c5fc2307-df9f-4caf-884f-c87c12e7c543)

4. 元数据增强设置界面可选择剧集元数据刷新的媒体库范围以及回溯天数

![image](https://github.com/user-attachments/assets/090f77c2-beb7-463b-8bd7-67f334a9a653)

**注意**：

1. 媒体库范围同时作用于追更模式和计划任务。
2. 刷新选项范围一般都全部启用，故设置界面已隐藏，可在配置文件`Strm Assistant_MetadataEnhanceOptions.json`中按需修改，重启生效。

`"EpisodeRefreshOptionScope": "NoOverview,NoImage,NonChineseOverview,DefaultEpisodeName,ReplaceCapturedImage"`

![image](https://github.com/user-attachments/assets/9f567f3f-8c02-48a9-aa12-fa3143f11c61)
