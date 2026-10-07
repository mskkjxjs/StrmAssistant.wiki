### 用途

添加自定义通知事件，增加额外的信息至通知内容中。"媒体深度删除"，"添加季集信息"，"媒体图像更新"为魔改功能。

![image](https://github.com/user-attachments/assets/b33cb084-f29d-4e21-884c-3f66cac14e9a)

![image](https://github.com/user-attachments/assets/e5cdee4a-3822-463a-a9b8-aa52922dacf3)

### 说明

#### 1. 媒体深度删除

主要用于接收方应用执行深度删除的操作。开启魔改开关后至通知设置界面中选择。

**说明**：

1. 仅在用户有主动删除媒体的意图时，才会发送深度删除通知。因文件系统的删除或改名，扫库后自动移除的，仅是数据库层面的删除，此类操作不会发送深度删除通知。
2. 若因文件权限或IO问题未能成功删除本地Strm或软链接的，不会发送深度删除通知。
3. 通知仅发送给操作删除的用户。
4. 支持任意通知接收方，比如webhook等，以下为tg通知示范。

**开发者约定**：事件id为`deep.delete`，`description`字段中`Mount Paths`为Strm或软链接的目标路径列表，每行一个，仅媒体文件，本地路径以及http链接都包含。

![image](https://github.com/user-attachments/assets/37654014-3ee3-40f3-a519-60c272ae9c5e)

#### 2. 添加季集信息

按电视节目分组的新增和删除通知中添加季集信息，支持任意通知接收方，比如webhook等，以下为tg通知示范。

![image](https://github.com/user-attachments/assets/bdc5f8e7-82e6-4413-8651-354feae9d71b)

**开发者约定**：季集信息只会在`description`字段第一行显示，多季的集信息以`/`分隔。

![image](https://github.com/user-attachments/assets/01c94578-0c88-4988-abd8-b32cb8acc6ab)

#### 3. [PRO]媒体元数据更新

仅限手工或通过RESTAPI更新元数据，且前后值不同，发送通知。

**开发者约定**：事件id为`metadata.update`，`description`会列出变更的字段，支持以下20个字段变更检测，配置文件`Strm Assistant_ExperienceEnhanceOptions.json`中的默认设置为`"MetadataUpdateTrackedFields": "Name,Overview,OriginalTitle,Tags,Genres"`

`Name,Overview,OriginalTitle,Tagline,OfficialRating,CustomRating,CriticRating,CommunityRating,IndexNumber,ParentIndexNumber,PremiereDate,ProductionYear,EndDate,RunTimeTicks,Tags,Genres,Studios,ProductionLocations,ProviderIds`,`SeriesOrder`

#### 4. [PRO]媒体图像更新

仅限手工或通过RESTAPI更新图像后发送通知，支持电影、合集、节目、季、集的所有图像类型。

**开发者约定**：事件id为`image.update`，`description`字段含图像类型，比如`Image Type: Primary`代表主海报。

#### 5. [PRO]合集项目变更

合集中添加或移除项目后发送通知。支持任意通知接收方，比如webhook等，以下为tg通知示范。

![image](https://github.com/user-attachments/assets/2bf68d21-bbff-483d-afed-d2b56dde4979)

**开发者约定**：事件id为`collection.items.added`或`collection.items.removed`

#### 6. 最爱有更新

最爱的剧集新增或者最爱的电影洗版时发送

**开发者约定**：事件id为`favorites.update`

#### 7. 片头片尾已更新

行为探测更新片头片尾时发送

**开发者约定**：事件id为`introskip.update`

### 隐藏功能

1. 追更模式开启时，当有需要视频截图或提取音乐的内嵌图像时，延迟发送入库通知，入库通知可获得图像信息。
2. 复制创建用户后自动清除复制的通知设置，为了避免意外的重复通知。
