### 介绍

UI功能非美化，主要是优化或改造UI相关的逻辑。

1. 电影剧集页面按偏好隐藏演职人员，非删除，仍可搜索，支持隐藏"无头像人员"，"仅显示演员"，"非中文名人员"
2. 对于缺少元数据匹配的剧集集标题自动补全显示，与Plex一致，美化多部分标题显示
3. 查看缺少的集支持`TMDB`，原生只支持`TVDB`，遵照媒体库设置的优先级，若无元数据刮削器则用`TMDB`，支持基于剧集组
4. 用户界面隐藏合集媒体库，非删除
5. [PRO]强制用户偏好设置，支持"强制媒体库排序"和"强制季集显示样式"
6. [PRO]显示电视节目总集数而非未观看数
7. [PRO]在主屏幕上显示媒体库项目数量标记
8. [PRO]按偏好调整项目的显示顺序，支持倒序显示季集
9. [PRO]在电视节目页面显示合集时，同时考虑季的合集归属
10. [PRO]按从新到旧显示日志

![image](https://github.com/user-attachments/assets/f34eb8d7-7d55-4f63-a85d-770a2f53f0b6)

### 说明

1. 开启"总集数代替未观看数"后，无法在节目和季页面标记或反映所有的集已看完，但不影响每集的状态
2. 关于"按偏好调整项目的显示顺序"
    1. 优化自然排序算法用于按"标题"排序：比如"白蛇：缘起"会排在"白蛇2：青蛇劫起"之前
    2. 优化库内合集按"加入日期"排序：考虑合集内项目的最早或最晚入库时间
3. 关于"在主屏幕上显示媒体库项目数量标记"
    1. 数字代表电影、电视节目、专辑总数，不含集的数量
    2. 音乐媒体库，合集媒体库的数量标记仅web端可见
4. 查看缺少的集有官方API，可做进一步自动化操作。

https://dev.emby.media/reference/RestAPI/TvShowsService/getShowsMissing.html
```
curl -X GET 'http://localhost:8096/emby/Shows/Missing?ParentId=37111&IncludeSpecials=false&IncludeUnaired=false&api_key=dae561d4567c49d2994669596d2e8f01' -H 'accept: application/json'
```

```
{"Items":[{"Name":"第 21 集","ServerId":"48a3cda0a9464611901ad10049cfa649","PremiereDate":"0001-01-01T00:00:00.0000000Z","Overview":"　　为了使良工恢复记忆，唤起她与宁采臣的生死情缘，燕赤霞冒死来到阴间，与秋容一起晓之以理，终于感动了宦娘， 答应相助。 这时，吕家张灯结彩准备娶亲，宁采臣则气得灵魂出窃，差点儿不能生还人间。　　为了使良工恢复记忆，唤起她与宁采臣 的生死情缘，燕赤霞冒死来到阴间，与秋容一起晓之以理，终于感动了宦娘，答应相助。 这时，吕家张灯结彩准备娶亲，宁采臣则气得 灵魂出窃，差点儿不能生还人间。","ProductionYear":1,"IndexNumber":21,"ParentIndexNumber":1,"ProviderIds":{"Tmdb":"2849187"},"Type":"Episode","SeriesName":"人鬼情缘","SeriesId":"37111","SeriesPrimaryImageTag":"913e0afab5c41fb73258851c769e9c98","LocationType":"Virtual"},{"Name":"第 22 集","ServerId":"48a3cda0a9464611901ad10049cfa649","PremiereDate":"0001-01-01T00:00:00.0000000Z","Overview":"　　吕家婚宴之夜，宦娘装作良工大闹喜堂，大骂吕子凯。燕赤霞重新作法，魂魄合一，使聂、良合 为一人，恢复记忆。宁采臣与聂小倩幸福地拥在一起，众人皆喜。几乎疯狂的吕子凯前来拼命，与燕赤霞一场恶战，宦娘关键时刻前来相助，杀了吕子凯，与燕赤霞双双升天而去。","ProductionYear":1,"IndexNumber":22,"ParentIndexNumber":1,"ProviderIds":{"Tmdb":"2849188"},"Type":"Episode","SeriesName":"人鬼情缘","SeriesId":"37111","SeriesPrimaryImageTag":"913e0afab5c41fb73258851c769e9c98","LocationType":"Virtual"}],"TotalRecordCount":2}
```

### 隐藏功能

启用`剧集集标题自动补全`功能选项后，会动态移除以下剧集匹配正则，否则如下2个片名会被解析为`2022`季，导致元数据匹配失败。移除后会被匹配为只有集编号，然后默认匹配第1季的元数据。

`string SeasonNumberAndEpisodeNumberExpression = "(?<![a-z]|[0-9])(?<seasonnumber>[0-9]+)(?:[ ._x-]*e|x|[ ._-]*ep[._ -]*|[ ._-]*episode[._ -]+)"`

> 廉政狙击.Mission.Run.2022.E01.60FPS.2160p.WEB-DL.H265.AAC.2Audio-SeeWEB.mkv

> Love.Between.Fairy.and.Devil.2022.E01.V2.WEB-DL.4k.H265.AAC-HDCTV.mp4

### 效果展示

1. 原始文件名为`廉政狙击.Mission.Run.2022.E01.60FPS.2160p.WEB-DL.H265.AAC.2Audio-SeeWEB.mkv`，在隐藏功能的作用下，所有集都正常匹配到第1季。由于TMDB没有第27集，Emby默认用文件名展示，优化后显示成第27集，图片来自视频截图。

![image](https://github.com/user-attachments/assets/de21edc0-eb73-451a-b4c0-360f10834049)

2. 查看缺少的集来自`TMDB`，支持基于剧集组

![image](https://github.com/user-attachments/assets/97f6c0c3-1566-493f-afe5-24d829ba5fe3)

3. 多部分若为上下集时，附加部分标题显示为`下部分`，若多集则显示为`第X部分`

![image](https://github.com/user-attachments/assets/cb39e89e-2f6e-425e-840f-56ae06ee2b16)
![image](https://github.com/user-attachments/assets/23989bf0-82bb-4a32-a5c9-a6ff54cbaa7b)

4. 倒序显示季集

![image](https://github.com/user-attachments/assets/827c14e8-e456-4db0-92ad-804dca960b8e)
![image](https://github.com/user-attachments/assets/5b679667-47e9-4a8f-9247-48a994a55cf0)
