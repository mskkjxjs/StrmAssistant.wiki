### 用途:

每30秒处理一批新增入库的，提取媒体信息，原生片头探测，以及基于行为的片头片尾标记同步，可多选。存量请使用计划任务。

![image](https://github.com/user-attachments/assets/b3a7565a-c7e7-4de5-85c7-0a657a9386e0)

### 说明

1. 当追更任务多选时，优先走原生片头探测的流程，不在范围内的会进入提取媒体信息的处理队列。
2. 原生片头探测以季为单位处理新入库的所有剧集。当某一季所有集的声纹提取完毕后，会自动开始计算整季的片头，不依赖原生的计划任务。按照原生逻辑，每一季至少要有2集才会处理，有的集数太少，计算得到的片头可信度(Confidence)为0就不会有片头，属于正常情况。
3. 后续新入库的集以及之前没有片头的集会统一纳入片头探测。当声纹信息量多了之后，之前可信度低的可能就会变高，从而产生片头标记。
4. 最爱与追更模式分离。`媒体信息提取`和`原生片头探测`有各自的最爱媒体库范围选择。

![image](https://github.com/user-attachments/assets/5484f903-1c57-445b-aa82-0e38d5681e64)

### 最爱的处理规则:

1. 电影或剧集加入最爱后自动开始处理
2. 最爱的电影洗版或剧集有更新后自动处理
3. 某一集加入最爱后，整个剧集被认为最爱，按以上逻辑处理
4. 非阻塞线程每30秒批量处理队列中未扫过的片子
5. 追更模式和计划任务同时运行时共享最大线程数

### Favorites Processing Rules:

1. Process once movies or series are added to favorites
2. Process once new items related to favorites are added
3. Same applies to episode but its entire series is covered for processing
4. Non-blocking thread processes all queued items every 30 seconds
5. Share the same max concurrent count with scheduled task
