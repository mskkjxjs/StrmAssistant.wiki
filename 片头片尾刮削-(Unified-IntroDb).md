### 功能介绍

类似于刮削TMDB元数据和海报，本功能用于刮削片头片尾的时间点，数据源来自于 [introdb.app](https://introdb.app) 和 [theintrodb.org](https://theintrodb.org)

为避免产生大量刮削请求，本功能仅在手动刷新剧集或电影时触发，旨在为待看剧集刮削片头片尾，用于各播放器，全库刷新不会触发。

### 操作说明

1. 剧集媒体库设置添加集的刮削器`Unified IntroDb`（片头片尾聚合刮削器），也支持电影媒体库（仅theintrodb有数据）
 
![image](https://github.com/user-attachments/assets/772feb85-dfae-4f1f-83cd-8a65600336f2)

2. （可选）查看网站是否已有片头片尾数据，比如：绝命毒师 https://introdb.app/shows/tt0903747 或 https://theintrodb.org/tv/1396

3. 刷新元数据，如果之前没有片头，选"搜索缺少的元数据"即可，否则选替换或者预先清除片头标记

![image](https://github.com/user-attachments/assets/6e61f930-ce5e-4288-9e3e-4182b546b086)

4. 用`Chapter API`插件查看刮削结果，带`#DB`后缀的即为来自"片头片尾聚合刮削器"的数据

![image](https://github.com/user-attachments/assets/63058d96-5d1a-4ac5-ac3b-4ce29e69c8fd)

### 注意事项

1. 现有数据以美剧为主，建议提前去网站查看，避免刮削国产剧，造成大量无效请求
2. 遇到刮削问题时，请查看日志中的网络请求记录，重点关注是否出现超时或如403,404,429等状态码
3. 优先请求 [introdb.app](https://introdb.app) 若无片头片尾数据则回退 [theintrodb.org](https://theintrodb.org)，后者需优质的科学IP才能正常访问。优先级可在片头片尾增强页面设置，提供apikey可提高每日使用限额，Tidb为theintrodb的简称。

![image](https://github.com/user-attachments/assets/be875f32-6f95-43bf-b7d5-77757607182e)
