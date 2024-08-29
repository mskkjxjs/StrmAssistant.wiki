### 用途:

Strm主打轻量，入库不扫媒体信息，除了追更的。入库刮削之后，计划任务多线程扫媒体信息，也可以不扫节省流量。

### 处理规则:

1. 电影或剧集加入最爱后自动提取媒体信息 (支持Strm/软链接/直连模式)
2. 最爱的电影洗版或剧集有更新后自动提取媒体信息 (仅支持Strm)
3. 某一集加入最爱后，整个剧集被认为最爱，按以上逻辑处理
4. 非阻塞线程每30秒批量处理队列中未扫过的片子
5. 追更模式和计划任务同时运行时共享最大 10 线程

### Processing Rules:

1. Extract media info once movies or series are added to favorites (both Strm and Non-Strm supported)
2. Extract media info once new items related to favorites are added (Strm only)
3. Same applies to episode but its entire series is covered for processing
4. Non-blocking thread processes all queued items every 30 seconds
5. Share the same max concurrent count with scheduled task
