### 问题汇总

1. Emby的演员名字不会被自动更新，即便`TMDB`上已经是中文，原来导入的英文名不会变
2. `nfo`导入的**新**演员，如果媒体库没有开启`TMDB`，演员头像默认不显示，需点击头像才会加载
3. 相同演员可能会重复，出现所谓"裂开"的效果
4. 每季的页面不显示演职人员（不同季的演员可能不同）
5. 节目系列的演职人员总是最后一季
6. 打开演员页面卡顿，因为每隔一段时间Emby就会请求所有刮削器更新人物简介

### 解决方案

1. 打开以下魔改开关，刷新元数据时会导入季的演职人员，更新节目系列的演职人员为各季合并，按照每季的演员次序交替排列，不含特别篇。

![image](https://github.com/user-attachments/assets/8bb7f176-5a78-49a3-be16-12c2d2212d6e)

2. 运行以下计划任务，会同步更新媒体库中所有演员信息为`TMDB`最新的，删除重复的演员（之后再刷新元数据即会再次出现），尝试从别名`also_known_as`获取中文并做繁简转换，以及为不显示头像的演员刷出头像。此功能共用次线程数。

![image](https://github.com/user-attachments/assets/2edef5d2-0e5a-4959-8d9d-0246ddeb5d47)

3. [PRO]演员刷新偏好设置可组合设置刷新策略

![image](https://github.com/user-attachments/assets/1c50d80a-8baa-46a8-a017-e9b1108e8e2b)

* "刷新30天未更新元数据"和"全量刷新元数据"用于控制是否全量刷演员的元数据；"刷新缺失头像"和"全量刷新头像"用于控制是否全量刷演员的头像；全量优先级高，但如果全都不选，所有演员都将跳过刷新。
* 演员头像刷新只是刮削了链接，打开媒体页面时才会懒加载实际头像图片。"预先下载头像"策略在刷新演员时即会下载头像图片，缺点是整个刷新过程会变慢。
* 社区版可手工修改配置文件`Strm Assistant_MetadataEnhanceOptions.json`中`RefreshPersonMode`调整刷新策略。默认值为`Default`，不扫30天内刷新或保存过的演员。`FullRefresh`无视刷新时间全量扫，`NoAdult`不更新"成人"演员信息。比如：`"RefreshPersonMode": "FullRefresh,NoAdult"`代表全量扫但不更新成人演员。`FullImageRefresh`代表无论是否有头像都刷新。保存设置后重启生效。

4. [PRO]打开演员页面时，避免请求所有刮削器更新人物简介

**注意**：

1. 演员是共享的，没有媒体库的概念，确保以下高级设置的首选元数据语言为中文。

![image](https://github.com/user-attachments/assets/9447a749-b8da-45d8-8ac4-b4b3ea7e9784)

2. 魔改支持从`Nfo`导入演员头像链接（如下`thumb`标签），这是Emby默认不加载纯`Nfo`元数据演员头像的根本原因，没有链接只能运行刷新演员计划任务。

**注意**：自NfoMetadata插件1.0.86.0版开始，已支持导入演员头像链接，此功能会自动屏蔽

![image](https://github.com/user-attachments/assets/33ae035d-e20c-4a08-83b5-32d6b7ebfdbb)

![image](https://github.com/user-attachments/assets/63e2e862-7acb-4b79-ada1-5fe35324bd35)

### 效果展示

1. 琅琊榜节目系列页面同时显示胡歌和黄晓明

![image](https://github.com/user-attachments/assets/ef1ca8c7-169e-48c8-a6a8-9e4cb91c9120)

2. 同步`TMDB`演员最新名字并刷出头像

![image](https://github.com/user-attachments/assets/c8c721a4-f78c-4a77-92eb-d3ae20f8c7df)
![image](https://github.com/user-attachments/assets/5ac98468-c067-4623-933c-f007da849888)

3. 获取演员中文别名

![image](https://github.com/user-attachments/assets/28ae7f34-1a88-4ca8-89ab-6821fde9e369)
![image](https://github.com/user-attachments/assets/61a23649-f6fc-43a0-b7d9-71f3d0c9f84d)

4. 删除"裂开"的演员，也可单独右键删除个别演员

![image](https://github.com/user-attachments/assets/d11bfff5-c818-4149-89ab-1f132fd13b4f)

<img width="343" height="412" alt="image" src="https://github.com/user-attachments/assets/3c51695d-0d55-4973-951b-390478275f09" />

### 日志

如果重复的演员被删除，日志会打印所有相关媒体项目的路径信息。

```
2024-10-05 10:52:07.354 Info Strm Assistant: RefreshPerson - Task Execute
2024-10-05 10:52:07.356 Info Strm Assistant: RefreshPerson - Number of Persons Before: 26
2024-10-05 10:52:07.360 Info Strm Assistant: RefreshPerson - Number of Duplicate Persons Deleted: 0
2024-10-05 10:52:07.361 Info Strm Assistant: RefreshPerson - Number of Persons After: 26
2024-10-05 10:52:08.901 Info Strm Assistant: RefreshPerson - Task 1/26 - 八挂海
2024-10-05 10:52:08.928 Info Strm Assistant: RefreshPerson - Task 2/26 - 日野聪
2024-10-05 10:52:08.931 Info Strm Assistant: RefreshPerson - Task 3/26 - 釘宮 理恵
2024-10-05 10:52:08.934 Info Strm Assistant: RefreshPerson - Task 4/26 - 山根 綺
2024-10-05 10:52:08.940 Info Strm Assistant: RefreshPerson - Task 5/26 - 日野麻里
2024-10-05 10:52:08.947 Info Strm Assistant: RefreshPerson - Task 6/26 - 广濑有纪
2024-10-05 10:52:08.949 Info Strm Assistant: RefreshPerson - Task 7/26 - 稗田 寧々
2024-10-05 10:52:08.955 Info Strm Assistant: RefreshPerson - Task 8/26 - 村田太志
2024-10-05 10:52:08.960 Info Strm Assistant: RefreshPerson - Task 9/26 - 高橋美佳子
2024-10-05 10:52:08.962 Info Strm Assistant: RefreshPerson - Task 10/26 - 川澄 綾子
2024-10-05 10:52:08.966 Info Strm Assistant: RefreshPerson - Task 11/26 - 井口裕香
2024-10-05 10:52:08.969 Info Strm Assistant: RefreshPerson - Task 12/26 - 堀江由衣
2024-10-05 10:52:08.971 Info Strm Assistant: RefreshPerson - Task 13/26 - 前野智昭
2024-10-05 10:52:08.978 Info Strm Assistant: RefreshPerson - Task 14/26 - 宮沢 きよこ
2024-10-05 10:52:08.980 Info Strm Assistant: RefreshPerson - Task 15/26 - 鳥羽 すの
2024-10-05 10:52:08.988 Info Strm Assistant: RefreshPerson - Task 16/26 - 楠大典
2024-10-05 10:52:08.990 Info Strm Assistant: RefreshPerson - Task 17/26 - 新井里美
2024-10-05 10:52:08.992 Info Strm Assistant: RefreshPerson - Task 18/26 - 高野麻里佳
2024-10-05 10:52:09.017 Info Strm Assistant: RefreshPerson - Task 19/26 - 石田美由紀
2024-10-05 10:52:09.028 Info Strm Assistant: RefreshPerson - Task 20/26 - Shizuka Izumi
2024-10-05 10:52:09.049 Info Strm Assistant: RefreshPerson - Task 21/26 - 藤原和和
2024-10-05 10:52:09.051 Info Strm Assistant: RefreshPerson - Task 22/26 - 陳豪
2024-10-05 10:52:09.054 Info Strm Assistant: RefreshPerson - Task 23/26 - 譚俊彥
2024-10-05 10:52:09.061 Info Strm Assistant: RefreshPerson - Task 24/26 - 龔嘉欣
2024-10-05 10:52:09.063 Info Strm Assistant: RefreshPerson - Task 25/26 - 張曦雯
2024-10-05 10:52:09.066 Info Strm Assistant: RefreshPerson - Task 26/26 - 姜大衛
2024-10-05 10:52:09.066 Info Strm Assistant: RefreshPerson - Task Complete
```

### 缓存

Emby TMDB演员元数据缓存6小时，如有问题可手工清除以下目录的内容。重复运行计划任务会优先使用缓存，因此速度会非常快。
```
config/cache/tmdb-people/
```

演员头像缓存目录
```
config/metadata/people/
```
