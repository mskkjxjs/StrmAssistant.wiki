### 介绍

UI功能非美化，主要是优化或改造UI相关的逻辑。现提供以下3个功能

1. 电影剧集页面按偏好隐藏演职人员，非删除，仍可搜索，支持隐藏`无头像人员`或`仅排除导演`
2. 对于缺少元数据匹配的剧集集标题自动补全显示，与Plex一致，效果如下展示
3. 查看缺少的集支持`TMDB`，原生只支持`TVDB`，遵照媒体库设置的优先级，若无则`TMDB`，支持基于剧集组
4. 首位管理员的自定义媒体库排序作用于所有用户
5. 避免扫库时自动创建合集媒体库，搭配删除合集媒体库使用

![image](https://github.com/user-attachments/assets/a6f2f59a-7509-4539-9dd3-89a79d92389e)

**注意**：

1. 这些都是动态魔改功能，暂不支持ARM平台
2. 查看缺少的集有官方API，可做进一步自动化操作。

https://dev.emby.media/reference/RestAPI/TvShowsService/getShowsMissing.html
```
curl -X GET 'http://localhost:8096/emby/Shows/Missing?ParentId=37111&IncludeSpecials=false&IncludeUnaired=false&api_key=dae561d4567c49d2994669596d2e8f01' -H 'accept: application/json'
```

```
{"Items":[{"Name":"第 21 集","ServerId":"48a3cda0a9464611901ad10049cfa649","PremiereDate":"0001-01-01T00:00:00.0000000Z","Overview":"　　为了使良工恢复记忆，唤起她与宁采臣的生死情缘，燕赤霞冒死来到阴间，与秋容一起晓之以理，终于感动了宦娘， 答应相助。 这时，吕家张灯结彩准备娶亲，宁采臣则气得灵魂出窃，差点儿不能生还人间。　　为了使良工恢复记忆，唤起她与宁采臣 的生死情缘，燕赤霞冒死来到阴间，与秋容一起晓之以理，终于感动了宦娘，答应相助。 这时，吕家张灯结彩准备娶亲，宁采臣则气得 灵魂出窃，差点儿不能生还人间。","ProductionYear":1,"IndexNumber":21,"ParentIndexNumber":1,"ProviderIds":{"Tmdb":"2849187"},"Type":"Episode","SeriesName":"人鬼情缘","SeriesId":"37111","SeriesPrimaryImageTag":"913e0afab5c41fb73258851c769e9c98","LocationType":"Virtual"},{"Name":"第 22 集","ServerId":"48a3cda0a9464611901ad10049cfa649","PremiereDate":"0001-01-01T00:00:00.0000000Z","Overview":"　　吕家婚宴之夜，宦娘装作良工大闹喜堂，大骂吕子凯。燕赤霞重新作法，魂魄合一，使聂、良合 为一人，恢复记忆。宁采臣与聂小倩幸福地拥在一起，众人皆喜。几乎疯狂的吕子凯前来拼命，与燕赤霞一场恶战，宦娘关键时刻前来相助，杀了吕子凯，与燕赤霞双双升天而去。","ProductionYear":1,"IndexNumber":22,"ParentIndexNumber":1,"ProviderIds":{"Tmdb":"2849188"},"Type":"Episode","SeriesName":"人鬼情缘","SeriesId":"37111","SeriesPrimaryImageTag":"913e0afab5c41fb73258851c769e9c98","LocationType":"Virtual"}],"TotalRecordCount":2}
```

### 附加功能

1. 复制媒体库

克隆一个配置相同的媒体库，非魔改功能，插件安装后即生效，无需配置。点击复制后刷新页面即可看到复制的媒体库。如果复制菜单项未出现，重启Emby并强制刷新页面，或者多点几次即可。仅Web端可用。同时提供了API，可做进一步自动化操作。

```
curl -X POST 'http://localhost:8096/Library/VirtualFolders/Copy' -H 'X-Emby-Token: dae561d4567c49d2994669596d2e8f01' -H 'accept: application/json' -H 'Content-Type: application/json' -d '{"Id": "35787"}'
```
![image](https://github.com/user-attachments/assets/3b1fc085-cdec-4fdb-aff4-54f06d72d3fa)

2. 删除合集媒体库

为合集媒体库添加`移除`菜单项功能，如果后悔了可运行以下命令重新创建。

![image](https://github.com/user-attachments/assets/66c2f947-545e-47ee-b086-7bbc5bdb0ee1)

<details>
<summary>查看创建合集媒体库命令</summary>

```
curl -X 'POST' \
  'http://localhost:8096/emby/Library/VirtualFolders?api_key=f38fe0ed6bad4126abf46a1dc63d4666' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
      "Name": "合集",
      "Locations": [],
      "CollectionType": "boxsets",
      "LibraryOptions": {
        "EnableArchiveMediaFiles": false,
        "EnablePhotos": true,
        "EnableRealtimeMonitor": true,
        "EnableMarkerDetection": false,
        "EnableMarkerDetectionDuringLibraryScan": false,
        "IntroDetectionFingerprintLength": 10,
        "EnableChapterImageExtraction": false,
        "ExtractChapterImagesDuringLibraryScan": false,
        "DownloadImagesInAdvance": true,
        "CacheImages": false,
        "PathInfos": [],
        "IgnoreHiddenFiles": false,
        "IgnoreFileExtensions": [],
        "SaveLocalMetadata": true,
        "SaveMetadataHidden": false,
        "SaveLocalThumbnailSets": false,
        "ImportPlaylists": true,
        "EnableAutomaticSeriesGrouping": true,
        "ShareEmbeddedMusicAlbumImages": true,
        "EnableEmbeddedTitles": false,
        "EnableAudioResume": false,
        "AutoGenerateChapters": true,
        "AutomaticRefreshIntervalDays": 0,
        "PlaceholderMetadataRefreshIntervalDays": 0,
        "PreferredMetadataLanguage": "",
        "PreferredImageLanguage": "",
        "ContentType": "boxsets",
        "MetadataCountryCode": "",
        "MetadataSavers": [
          "Nfo"
        ],
        "DisabledLocalMetadataReaders": [],
        "LocalMetadataReaderOrder": [
          "Nfo"
        ],
        "DisabledLyricsFetchers": [],
        "SaveLyricsWithMedia": true,
        "LyricsDownloadMaxAgeDays": 180,
        "LyricsFetcherOrder": [],
        "LyricsDownloadLanguages": [],
        "DisabledSubtitleFetchers": [],
        "SubtitleFetcherOrder": [],
        "SkipSubtitlesIfEmbeddedSubtitlesPresent": false,
        "SkipSubtitlesIfAudioTrackMatches": false,
        "SubtitleDownloadLanguages": [],
        "SubtitleDownloadMaxAgeDays": 180,
        "RequirePerfectSubtitleMatch": true,
        "SaveSubtitlesWithMedia": true,
        "ForcedSubtitlesOnly": false,
        "HearingImpairedSubtitlesOnly": false,
        "TypeOptions": [
          {
            "Type": "BoxSet",
            "MetadataFetchers": [
              "TheMovieDb"
            ],
            "MetadataFetcherOrder": [
              "TheMovieDb"
            ],
            "ImageFetchers": [
              "FanArt",
              "TheMovieDb",
              "Dynamic Image Provider"
            ],
            "ImageFetcherOrder": [
              "FanArt",
              "TheMovieDb",
              "Dynamic Image Provider"
            ],
            "ImageOptions": [
              {
                "Type": "Primary",
                "Limit": 1,
                "MinWidth": 0
              },
              {
                "Type": "Art",
                "Limit": 0,
                "MinWidth": 0
              },
              {
                "Type": "BoxRear",
                "Limit": 0,
                "MinWidth": 0
              },
              {
                "Type": "Banner",
                "Limit": 0,
                "MinWidth": 0
              },
              {
                "Type": "Box",
                "Limit": 0,
                "MinWidth": 0
              },
              {
                "Type": "Disc",
                "Limit": 0,
                "MinWidth": 0
              },
              {
                "Type": "Logo",
                "Limit": 1,
                "MinWidth": 0
              },
              {
                "Type": "Menu",
                "Limit": 0,
                "MinWidth": 0
              },
              {
                "Type": "Thumb",
                "Limit": 1,
                "MinWidth": 0
              },
              {
                "Type": "Backdrop",
                "Limit": 1,
                "MinWidth": 1280
              }
            ]
          }
        ],
        "CollapseSingleItemFolders": true,
        "EnableAdultMetadata": false,
        "ImportCollections": false,
        "MinCollectionItems": 2,
        "MinResumePct": 5,
        "MaxResumePct": 90,
        "MinResumeDurationSeconds": 120,
        "ThumbnailImagesIntervalSeconds": -1,
        "SampleIgnoreSize": 314572800
      }
}'
```

</details>

参考方法来自 https://emby.media/community/index.php?/topic/127031-createrestore-collections-library-on-new-install/

3. 优化剧集匹配

动态移除以下剧集匹配正则，否则如下2个片名会被解析为`2022`季，导致元数据匹配失败。移除后会被匹配为只有集编号，然后默认匹配元数据的第1季。

`string SeasonNumberAndEpisodeNumberExpression = "(?<![a-z]|[0-9])(?<seasonnumber>[0-9]+)(?:[ ._x-]*e|x|[ ._-]*ep[._ -]*|[ ._-]*episode[._ -]+)"`

> 廉政狙击.Mission.Run.2022.E01.60FPS.2160p.WEB-DL.H265.AAC.2Audio-SeeWEB.mkv

> Love.Between.Fairy.and.Devil.2022.E01.V2.WEB-DL.4k.H265.AAC-HDCTV.mp4

### 效果展示

原始文件名为`廉政狙击.Mission.Run.2022.E01.60FPS.2160p.WEB-DL.H265.AAC.2Audio-SeeWEB.mkv`，在隐藏功能的作用下，所有集都正常匹配到第1季。由于TMDB没有第27集，Emby默认用文件名展示，优化后显示成第27集，图片来自视频截图。

![image](https://github.com/user-attachments/assets/de21edc0-eb73-451a-b4c0-360f10834049)

查看缺少的集来自`TMDB`

![image](https://github.com/user-attachments/assets/97f6c0c3-1566-493f-afe5-24d829ba5fe3)
