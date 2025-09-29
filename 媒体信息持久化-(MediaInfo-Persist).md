### 用途

重新建库或者媒体库路径变化后，只能重扫媒体信息，带来不必要的流量和时间浪费。媒体信息持久化可以把提取的媒体信息保存一份至`json`文件，存于媒体文件同目录或指定根目录下，将来可用于恢复。

![image](https://github.com/user-attachments/assets/4f72ff62-5f2f-4cf3-add2-76ab65fed47f)

### 生成

1. 持久化的媒体信息存于`视频文件名-mediainfo.json`文件中，如图所示。媒体信息`json`文件同时包含章节片头等信息，可一并恢复，只要文件命名符合这个标准。`可选媒体信息 JSON 根目录`选项适用于网盘挂载的场景，可把`json`文件统一保存至指定的本地目录，该目录下会生成跟媒体库路径一致的目录结构（可以理解为平行空间），恢复时注意匹配。

![image](https://github.com/user-attachments/assets/b17bc2a6-368b-4662-91aa-dc25365e9e84)

2. 对于已有媒体信息的媒体，可运行以下计划任务一次性完成媒体信息持久化。结合`可选媒体信息 JSON 根目录`选项，可变相作为备份使用，从数据库一次性导出最新的媒体信息至json文件。

![image](https://github.com/user-attachments/assets/93e37d66-2274-4d02-8250-7fd906657cd2)

3. 当独占模式同时启用时，会自动做持久化操作，即`json`的生成，恢复和更新。
4. 视频和音乐都支持持久化
5. （魔改功能）支持章节片头片尾变更检测，一旦有更新会重写`json`文件。

### 恢复

1. 新入库时或者扫库时，对于没有媒体信息的媒体会自动恢复json
2. 若有bif视频预览缩略图文件，在恢复json的同时会一并恢复
3. 运行以下3个提取类的计划任务时，会优先从json和bif提取，没有才会做实际提取
4. 当打开`媒体信息恢复模式`时，则不会发生任何实际提取，仅用于恢复
5. 当已有媒体信息时，运行提取声纹计划任务可单独恢复片头片尾标记
6. 当已有媒体信息时，运行提取视频预览缩略图计划任务可单独恢复bif文件

![image](https://github.com/user-attachments/assets/8192ada4-b3c1-4fac-8dbd-f2b94e91889e)

### 注意

1. 确保Emby有媒体目录的写入权限
2. 扫库入库恢复`json`时无视媒体库范围的设置，尽可能恢复
3. `ZeroFingerprintConfidence`为声纹可信度是否为0的标识，将来恢复后可避免整季重复提取声纹

### 清理

以下命令可一键递归删除当前目录下所有持久化的`json`文件

linux
```
find . -type f -name '*-mediainfo.json' -exec rm -f {} +
```

win
```
for /r %i in (*-mediainfo.json) do del /q "%i"
```

### 示例

以下为持久化的`json`文件示例，包含了媒体信息和章节片头信息。

```
[
  {
    "MediaSourceInfo": {
      "Chapters": [],
      "Protocol": "File",
      "Type": "Default",
      "Container": "mkv",
      "Size": 2502511395,
      "Name": "Anna.DC.S01E01.2022.1080p.AMZN.WEB-DL.x264.DDP2.0-ADWeb",
      "IsRemote": true,
      "HasMixedProtocols": false,
      "RunTimeTicks": 35627840000,
      "SupportsTranscoding": true,
      "SupportsDirectStream": true,
      "SupportsDirectPlay": true,
      "IsInfiniteStream": false,
      "RequiresOpening": false,
      "RequiresClosing": false,
      "RequiresLooping": false,
      "SupportsProbing": false,
      "MediaStreams": [
        {
          "Codec": "h264",
          "ColorTransfer": "bt709",
          "ColorPrimaries": "bt709",
          "ColorSpace": "bt709",
          "TimeBase": "1/1000",
          "VideoRange": "SDR",
          "DisplayTitle": "1080p H264",
          "NalLengthSize": "4",
          "IsInterlaced": false,
          "BitRate": 5619226,
          "BitDepth": 8,
          "RefFrames": 1,
          "IsDefault": true,
          "IsForced": false,
          "IsHearingImpaired": false,
          "Height": 1040,
          "Width": 1920,
          "AverageFrameRate": 23.976025,
          "RealFrameRate": 23.976025,
          "Profile": "High",
          "Type": "Video",
          "AspectRatio": "1.85:1",
          "Index": 0,
          "IsExternal": false,
          "IsTextSubtitleStream": false,
          "SupportsExternalStream": false,
          "Protocol": "File",
          "PixelFormat": "yuv420p",
          "Level": 40,
          "IsAnamorphic": true,
          "ExtendedVideoType": "None",
          "ExtendedVideoSubType": "None",
          "ExtendedVideoSubTypeDescription": "None",
          "AttachmentSize": 0
        },
        {
          "Codec": "eac3",
          "Language": "kor",
          "TimeBase": "1/1000",
          "DisplayTitle": "Korean EAC3 stereo (默认)",
          "DisplayLanguage": "Korean",
          "IsInterlaced": false,
          "ChannelLayout": "stereo",
          "BitRate": 224000,
          "Channels": 2,
          "SampleRate": 48000,
          "IsDefault": true,
          "IsForced": false,
          "IsHearingImpaired": false,
          "Type": "Audio",
          "Index": 1,
          "IsExternal": false,
          "IsTextSubtitleStream": false,
          "SupportsExternalStream": false,
          "Protocol": "File",
          "ExtendedVideoType": "None",
          "ExtendedVideoSubType": "None",
          "ExtendedVideoSubTypeDescription": "None",
          "AttachmentSize": 0
        },
        {
          "Codec": "subrip",
          "Language": "eng",
          "TimeBase": "1/1000",
          "DisplayTitle": "English (SUBRIP)",
          "DisplayLanguage": "English",
          "IsInterlaced": false,
          "IsDefault": false,
          "IsForced": false,
          "IsHearingImpaired": false,
          "Type": "Subtitle",
          "Index": 2,
          "IsExternal": false,
          "IsTextSubtitleStream": true,
          "SupportsExternalStream": true,
          "Protocol": "File",
          "ExtendedVideoType": "None",
          "ExtendedVideoSubType": "None",
          "ExtendedVideoSubTypeDescription": "None",
          "AttachmentSize": 0,
          "SubtitleLocationType": "InternalStream"
        },
        {
          "Codec": "subrip",
          "Language": "zho",
          "TimeBase": "1/1000",
          "DisplayTitle": "Chinese Simplified (默认 SUBRIP)",
          "DisplayLanguage": "Chinese Simplified",
          "IsInterlaced": false,
          "IsDefault": true,
          "IsForced": false,
          "IsHearingImpaired": false,
          "Type": "Subtitle",
          "Index": 3,
          "IsExternal": false,
          "IsTextSubtitleStream": true,
          "SupportsExternalStream": true,
          "Protocol": "File",
          "ExtendedVideoType": "None",
          "ExtendedVideoSubType": "None",
          "ExtendedVideoSubTypeDescription": "None",
          "AttachmentSize": 0,
          "SubtitleLocationType": "InternalStream"
        },
        {
          "Codec": "subrip",
          "Language": "zho",
          "TimeBase": "1/1000",
          "DisplayTitle": "Chinese Simplified (SUBRIP)",
          "DisplayLanguage": "Chinese Simplified",
          "IsInterlaced": false,
          "IsDefault": false,
          "IsForced": false,
          "IsHearingImpaired": false,
          "Type": "Subtitle",
          "Index": 4,
          "IsExternal": false,
          "IsTextSubtitleStream": true,
          "SupportsExternalStream": true,
          "Protocol": "File",
          "ExtendedVideoType": "None",
          "ExtendedVideoSubType": "None",
          "ExtendedVideoSubTypeDescription": "None",
          "AttachmentSize": 0,
          "SubtitleLocationType": "InternalStream"
        },
        {
          "Codec": "subrip",
          "Language": "kor",
          "TimeBase": "1/1000",
          "DisplayTitle": "Korean (SUBRIP)",
          "DisplayLanguage": "Korean",
          "IsInterlaced": false,
          "IsDefault": false,
          "IsForced": false,
          "IsHearingImpaired": false,
          "Type": "Subtitle",
          "Index": 5,
          "IsExternal": false,
          "IsTextSubtitleStream": true,
          "SupportsExternalStream": true,
          "Protocol": "File",
          "ExtendedVideoType": "None",
          "ExtendedVideoSubType": "None",
          "ExtendedVideoSubTypeDescription": "None",
          "AttachmentSize": 0,
          "SubtitleLocationType": "InternalStream"
        }
      ],
      "Formats": [],
      "Bitrate": 5619226,
      "RequiredHttpHeaders": {},
      "AddApiKeyToDirectStreamUrl": false,
      "ReadAtNativeFramerate": false
    },
    "Chapters": [
      {
        "StartPositionTicks": 0,
        "Name": "章节 1",
        "MarkerType": "Chapter",
        "ChapterIndex": 0
      },
      {
        "StartPositionTicks": 0,
        "Name": "片头",
        "MarkerType": "IntroStart",
        "ChapterIndex": 1
      },
      {
        "StartPositionTicks": 240049751,
        "Name": "片尾",
        "MarkerType": "IntroEnd",
        "ChapterIndex": 2
      },
      {
        "StartPositionTicks": 3000000000,
        "Name": "章节 2",
        "MarkerType": "Chapter",
        "ChapterIndex": 3
      },
      {
        "StartPositionTicks": 6000000000,
        "Name": "章节 3",
        "MarkerType": "Chapter",
        "ChapterIndex": 4
      },
      {
        "StartPositionTicks": 9000000000,
        "Name": "章节 4",
        "MarkerType": "Chapter",
        "ChapterIndex": 5
      },
      {
        "StartPositionTicks": 12000000000,
        "Name": "章节 5",
        "MarkerType": "Chapter",
        "ChapterIndex": 6
      },
      {
        "StartPositionTicks": 15000000000,
        "Name": "章节 6",
        "MarkerType": "Chapter",
        "ChapterIndex": 7
      },
      {
        "StartPositionTicks": 18000000000,
        "Name": "章节 7",
        "MarkerType": "Chapter",
        "ChapterIndex": 8
      },
      {
        "StartPositionTicks": 21000000000,
        "Name": "章节 8",
        "MarkerType": "Chapter",
        "ChapterIndex": 9
      },
      {
        "StartPositionTicks": 24000000000,
        "Name": "章节 9",
        "MarkerType": "Chapter",
        "ChapterIndex": 10
      },
      {
        "StartPositionTicks": 27000000000,
        "Name": "章节 10",
        "MarkerType": "Chapter",
        "ChapterIndex": 11
      },
      {
        "StartPositionTicks": 30000000000,
        "Name": "章节 11",
        "MarkerType": "Chapter",
        "ChapterIndex": 12
      },
      {
        "StartPositionTicks": 33000000000,
        "Name": "章节 12",
        "MarkerType": "Chapter",
        "ChapterIndex": 13
      }
    ],
    "ZeroFingerprintConfidence": false
  }
]
```
