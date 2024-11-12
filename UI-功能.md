### 介绍

UI功能非美化，主要是优化或改造UI相关的逻辑。现提供以下3个功能

1. 电影剧集页面隐藏无头像人员，非删除，仍可搜索
2. 对于缺少元数据匹配的剧集集标题自动补全显示，与Plex一致，效果如下展示
3. 首位管理员的自定义媒体库排序作用于所有用户

![image](https://github.com/user-attachments/assets/7206eda6-97db-4707-85ea-f930d2615e8c)

**注意**：这是一个动态魔改功能，暂不支持ARM平台

### 附加功能

1. 复制媒体库

克隆一个配置相同的媒体库，非魔改功能，插件安装后即生效，无需配置。点击复制后刷新页面即可看到复制的媒体库。如果复制菜单项未出现，重启Emby并强制刷新页面，或者多点几次即可。仅Web端可用。

![image](https://github.com/user-attachments/assets/db17f3fc-0c36-432b-9d09-8d7080d93b2d)

2. 优化剧集匹配

动态移除以下剧集匹配正则，否则如下2个片名会被解析为`2022`季，导致元数据匹配失败。移除后会被匹配为只有集编号，然后默认匹配元数据的第1季。

`string SeasonNumberAndEpisodeNumberExpression = "(?<![a-z]|[0-9])(?<seasonnumber>[0-9]+)(?:[ ._x-]*e|x|[ ._-]*ep[._ -]*|[ ._-]*episode[._ -]+)"`

> 廉政狙击.Mission.Run.2022.E01.60FPS.2160p.WEB-DL.H265.AAC.2Audio-SeeWEB.mkv

> Love.Between.Fairy.and.Devil.2022.E01.V2.WEB-DL.4k.H265.AAC-HDCTV.mp4

### 效果展示

原始文件名为`廉政狙击.Mission.Run.2022.E01.60FPS.2160p.WEB-DL.H265.AAC.2Audio-SeeWEB.mkv`，在隐藏功能的作用下，所有集都正常匹配到第1季。由于TMDB没有第27集，Emby默认用文件名展示，优化后显示成第27集，图片来自视频截图。

![image](https://github.com/user-attachments/assets/de21edc0-eb73-451a-b4c0-360f10834049)
