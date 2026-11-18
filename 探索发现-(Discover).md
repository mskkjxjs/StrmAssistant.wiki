### 设计

从播放端的角度，探索片单，观看预告片，发出订阅请求，最终自动入库的体验。聚焦库中尚未收录的影视剧，既可探索新片和热门内容，也可快速发现缺失资源。

### 功能

插件的"探索发现"页面可启用探索发现频道

![image](https://github.com/user-attachments/assets/c51ae0ee-d389-4a9d-85f1-226e4f6625fe)

1. 频道名称可自定义，比如：豆瓣推荐，我的发现，探索频道
2. 支持自定义豆瓣合集，使用英文逗号分隔多个，格式为`合集标识|名称|数量`，不填名称自动用合集原名称，不填数量获取全部。

若有变更，点击保存后会开始自动刷新。运行以下Emby原生的"Refresh Internet Channels"计划任务用于定时刷新，建议刷新频率为每天。刷新之后合集目录的海报会随机更新，频道主封面为自动生成的四图拼贴海报，也可自己设置封面（不会被覆盖）

![image](https://github.com/user-attachments/assets/bdbc5e84-dd67-407e-b11f-a91e6e22cf66)

3. 支持播放预告片，无需提前下载，可搜索（搜索范围需包含预告片）
4. 标语处会显示库中是否已有的状态: `✅ IN LIBRARY` 或 `🔍 MISSING`，库中已有的会在"其他相似"中第一个列出，运行"Refresh Internet Channels"计划任务才会更新该状态。

![image](https://github.com/user-attachments/assets/14e9ac68-1ec4-45d0-8156-95be2f20e22a)

5. 收藏按钮用于发出"媒体订阅请求"（仅在该频道中触发），需在通知设置中配置Webhook，具体说明看配套的MoviePilot插件说明 https://github.com/sjtuross/MoviePilot-Plugins

![image](https://github.com/user-attachments/assets/72c113c3-a5a3-410a-bcea-7afac76cb88e)

![image](https://github.com/user-attachments/assets/4b8b559d-6a93-43d0-b22e-c189cadc058c)

6. 筛选器中的"收藏"用于找出已订阅，"3D"用于找出缺失的（借用3D实现这个功能）

![image](https://github.com/user-attachments/assets/063f1517-9df3-4dff-9a4c-b23333a4ab32)

### 说明

1. 豆瓣合集标识哪里找？打开豆瓣app找到顶部的"豆瓣榜单"，选择感兴趣的榜单，右上角获取分享链接即可得到，比如：`ECMNABFUI`即为"第79届戛纳电影节获奖名单"。
2. 构建豆瓣元数据可能造成当前处于流控状态，会造成无法刷新豆瓣合集，查看日志确认。
