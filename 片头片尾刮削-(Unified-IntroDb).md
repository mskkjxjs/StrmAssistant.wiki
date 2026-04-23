### 功能介绍

类似于刮削TMDB元数据和海报，本功能用于刮削片头片尾的时间点，数据源来自于 [introdb.app](https://introdb.app) 和 [theintrodb.org](https://theintrodb.org)，在此对这些由社区共同贡献和维护的数据服务表示感谢。

### 操作说明

1. 剧集媒体库设置添加集的刮削器`Unified IntroDb`，名为"片头片尾聚合刮削器"
 
![image](https://github.com/user-attachments/assets/772feb85-dfae-4f1f-83cd-8a65600336f2)

2. 刷新元数据，如果之前没有片头，选"搜索缺少的元数据"即可，否则选择替换或者预先清除片头标记

![image](https://github.com/user-attachments/assets/6e61f930-ce5e-4288-9e3e-4182b546b086)

3. 用`Chapter API`插件查看刮削结果，带`#DB`后缀的即为来自"片头片尾聚合刮削器"的数据

![image](https://github.com/user-attachments/assets/63058d96-5d1a-4ac5-ac3b-4ce29e69c8fd)

### 注意事项

1. 为避免影响扫库速度，新增入库的剧集不做自动的片头片尾刮削
2. 现有数据以美剧为主，可提前去网站查看，建议避免刮削国产剧，造成大量无效请求
3. 优先请求 [introdb.app](https://introdb.app) 若无片头片尾数据则回退 [theintrodb.org](https://theintrodb.org)，后者需优质的科学IP才能正常访问
