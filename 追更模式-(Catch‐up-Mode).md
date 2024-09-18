### 用途:

新增入库实时提取媒体信息。存量请使用计划任务。最爱与追更模式分离。

![image](https://github.com/user-attachments/assets/09040cf8-d949-4ffe-9db6-8200cbb32c75)

![image](https://github.com/user-attachments/assets/5484f903-1c57-445b-aa82-0e38d5681e64)

### 最爱的处理规则:

1. 电影或剧集加入最爱后自动提取媒体信息 (支持Strm/软链接/直连模式)
2. 最爱的电影洗版或剧集有更新后自动提取媒体信息 (仅支持Strm)
3. 某一集加入最爱后，整个剧集被认为最爱，按以上逻辑处理
4. 非阻塞线程每30秒批量处理队列中未扫过的片子
5. 追更模式和计划任务同时运行时共享最大 10 线程

### Favorites Processing Rules:

1. Extract media info once movies or series are added to favorites (both Strm and Non-Strm supported)
2. Extract media info once new items related to favorites are added (Strm only)
3. Same applies to episode but its entire series is covered for processing
4. Non-blocking thread processes all queued items every 30 seconds
5. Share the same max concurrent count with scheduled task
