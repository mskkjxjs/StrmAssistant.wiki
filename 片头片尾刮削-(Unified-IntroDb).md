### 功能

类似于刮削TMDB元数据和海报，本功能用于刮削片头片尾的时间点，数据源来自于 [theintrodb.org](https://theintrodb.org) / [introdb.app](https://introdb.app) / [skipdb.tv](https://skipdb.tv)

### 操作

1. 剧集媒体库设置添加集的刮削器`Unified IntroDb`（片头片尾聚合刮削器），也支持电影媒体库（仅theintrodb有数据）

![image](https://github.com/user-attachments/assets/772feb85-dfae-4f1f-83cd-8a65600336f2)

2. （可选）查看网站是否已有片头片尾数据，比如：绝命毒师 https://theintrodb.org/tv/1396 或 https://introdb.app/shows/tt0903747 或 https://skipdb.tv/title/tt0903747

3. 刷新元数据，如果之前没有片头，选"搜索缺少的元数据"即可，否则选替换或者预先清除片头标记

![image](https://github.com/user-attachments/assets/6e61f930-ce5e-4288-9e3e-4182b546b086)

4. 用`Chapter API`插件查看刮削结果，带`#DB`后缀的即为来自"片头片尾聚合刮削器"的数据

![image](https://github.com/user-attachments/assets/63058d96-5d1a-4ac5-ac3b-4ce29e69c8fd)

### 注意

1. 为避免产生大量刮削请求或拖慢入库时的刮削速度，本功能仅在手动刷新剧集或电影时触发，旨在为待看的片刮削片头片尾，用于各播放器。日常少量入库，如需自动刮削片头片尾，可启用下图所示的功能开关。
2. 现有数据以美剧为主，建议提前去网站查看，避免刮削国产剧，造成大量无效请求。
3. 遇到刮削问题时，请查看日志中的网络请求记录，重点关注是否出现超时或如403,404,429等状态码。
4. 刮削的数据有6小时缓存，失效后才会再次请求API获取。
5. 刮削源的优先级可设置，默认为`Tidb,IntroDb,SkipDb`，按顺序尝试直到成功，也可以只填一个，提供apikey可提高每日使用限额（SkipDb不需要），Tidb为theintrodb的简称，需优质的科学IP才能正常访问。

![image](https://github.com/user-attachments/assets/89e26e18-7b3c-47a0-8283-683e207d16fa)
