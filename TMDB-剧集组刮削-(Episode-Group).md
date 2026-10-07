### 用途

同一部电视节目在不同的地区或不同的发行渠道，会因剪辑或内容的增删产生不同的季集。`TMDB`的解决方案就是剧集组，每一个剧集组可以对所有集（包括特别篇中的）进行重组来管理。当获得的片源不符合默认的季集，只有利用指定的剧集组刮削才能获得正确的元数据和图片。

### 使用

1. 以纸房子为例 https://www.themoviedb.org/tv/71446-la-casa-de-papel 默认为3季，同时提供了6个额外的剧集组

![image](https://github.com/user-attachments/assets/b2b7c7c1-6fd3-4e0a-b47b-476ba8807686)

2. 以下是NF发行的5季48集的版本，符合这个剧集组`Parts (edited version) (数字)` https://www.themoviedb.org/tv/71446-la-casa-de-papel/episode_group/5eb730dfca7ec6001f7beb51 尾部即为剧集组ID`5eb730dfca7ec6001f7beb51`

![image](https://github.com/user-attachments/assets/855e8682-35f9-4e86-84f0-958c2d802e1d)

3. 元数据增强区域启用`支持剧集组刮削 TMDB`

![image](https://github.com/user-attachments/assets/a9f03742-668e-4172-afec-8dd872c9f0ab)

4. 先按默认方式入库，完成后在节目系列上编辑元数据，输入剧集组ID`5eb730dfca7ec6001f7beb51`，保存后选择刷新媒体元数据，覆盖所有元数据且替换现有图像。

![image](https://github.com/user-attachments/assets/860bcf99-5274-45e1-a461-6c9f882dec3b)

5. 如果没有符合的`TMDB`官方剧集组怎么办？支持外部源剧集组，json文件格式参考[本地剧集组刮削](本地剧集组刮削)

![image](https://github.com/user-attachments/assets/30c2c370-122f-4f60-bd1f-8e1c2c184afe)

6. 查看缺少的集支持基于剧集组

![image](https://github.com/user-attachments/assets/912b171a-df2d-4770-bbc5-7c7f9ccd3e0f)

### 说明

1. 媒体库元数据语言为中文时，不会导入英语季标题（保留默认即第 1 季等），如果选了`TMDB`日语备选，除了中文也会导入日文的季标题。
2. 不刮削原默认季的标题，简介和演员，但json扩展支持自定义季的标题，简介和首播日期，参考[本地剧集组刮削](本地剧集组刮削)
3. Emby对季的元数据有自动补全机制。入库后再次刷新缺失的元数据后，首播日期 (PremiereDate) 和年份 (ProductionYear) 会自动取季中所有集的最小值生成。
4. 有限支持季海报，大于默认最大季的季号映射到对应组中剧集出现频率最高的季上。虽然默认刮削的季图片会重复，但还能在Emby里面搜索选择想要的季图片。
5. 自`4.11.0.5`起，Emby官方支持`TMDB`剧集组。为避免冲突，当某个节目的文件顺序设置为非默认时，插件的剧集组刮削会自动屏蔽。如果要使用外部源剧集组、本地剧集组以及本地`TMDB`剧集组整合功能，请将该节目的文件顺序保持为"默认"。

![image](https://github.com/user-attachments/assets/94138e13-315a-442e-8693-31a3faed950f)

### 效果

1. 以下为纸房子第5季的刮削结果

![image](https://github.com/user-attachments/assets/b5aade94-6f36-40db-916b-fb67c26c4da5)

2. 以下为物语系列季标题和季海报的刮削结果，剧集组为 https://www.themoviedb.org/tv/46195/episode_group/5ad0ec240e0a26303f00d84d

![image](https://github.com/user-attachments/assets/2db9e582-bbe0-45a2-8be7-e18ead573cb1)

### 缓存

插件为任意剧集组实现了两层缓存，第一层为LRU内存缓存最近使用的20个剧集组信息，第二层为文件缓存，6小时内有效，保存在TMDB插件相同的缓存目录中。缓存失效后才会请求TMDB API获取。

比如`C:\Users\admin\AppData\Roaming\Emby-Server\programdata\cache\tmdb-tv\71446`这个目录，71446为纸房子的TMDB ID，`5eb730dfca7ec6001f7beb51.json`即为剧集组的json文件缓存。

![image](https://github.com/user-attachments/assets/cbfcd0cb-6b5a-4d82-9ef4-c4daeddd89bb)
