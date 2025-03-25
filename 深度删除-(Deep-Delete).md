### 功能

删除媒体时，级联删除**Strm或软链接**的目标文件，以及相关文件如nfo、json、图片、字幕等，若所在目录最终为空也会被连带删除。

![image](https://github.com/user-attachments/assets/7ca7dc17-359e-4d3f-a4a1-7429cbfb437e)

### 说明

1. 仅在用户有主动删除媒体的意图时（即如下图中的几个操作），才会触发深度删除。因文件系统的删除或改名，扫库后自动移除的，仅是数据库层面的删除，此类操作不会触发深度删除。
2. 若因文件权限或IO问题未能成功删除本地Strm或软链接的，不会触发深度删除。
3. 对于Strm，仅支持本地路径的形式，http形式的请参考 [通知系统增强 (Notification)](通知系统增强-(Notification))
4. 相关文件以媒体的目标文件名为基准来确定。比如Strm的目标文件为`/115/test/movie_exclusive/黑豹2 (2022) {tmdb-505642}/黑豹2 (2022) - 4K.mkv`，则`黑豹2 (2022) - 4K`开头的nfo、json、图片、字幕等会被连带删除。
5. 若最终目录为空也会被连带删除，并向上删除所有空的父目录。若要保留某空的父目录，请任意放一个占位文件。
6. 网盘挂载的文件删除速度由相关挂载软件的QPS决定。
7. 这是一个动态魔改功能，暂不支持ARM平台。

![image](https://github.com/user-attachments/assets/de0ad060-171e-4e5c-8a22-ce33deceaecc)

![image](https://github.com/user-attachments/assets/1d880055-59a4-479d-a762-46b4603b2bdf)

![image](https://github.com/user-attachments/assets/bc4b68d6-2313-4040-9dda-27e4fed46468)

### 日志

此日志为以上示例的删除过程，最终删除了所有网盘文件以及所在的空文件夹。

```
2025-02-14 21:18:06.183 Info Strm Assistant: DeepDelete - Attempting to delete file: M:\115\test\movie_exclusive\黑豹2 (2022) {tmdb-505642}\黑豹2 (2022) - 4K.mkv
2025-02-14 21:18:06.496 Info Strm Assistant: DeepDelete - Attempting to delete file: M:\115\test\movie_exclusive\黑豹2 (2022) {tmdb-505642}\黑豹2 (2022) - 4K.chs.ass
2025-02-14 21:18:07.389 Info Strm Assistant: DeepDelete - Attempting to delete file: M:\115\test\movie_exclusive\黑豹2 (2022) {tmdb-505642}\黑豹2 (2022) - 4K.cht.ass
2025-02-14 21:18:08.403 Info Strm Assistant: DeepDelete - Attempting to delete file: M:\115\test\movie_exclusive\黑豹2 (2022) {tmdb-505642}\Black.Panther.Wakanda.Forever.2022.UHD.BluRay.2160p.x265.10bit.HDR.2Audio.mUHD-FRDS.mkv
2025-02-14 21:18:09.480 Info Strm Assistant: DeepDelete - Attempting to delete empty folder: M:\115\test\movie_exclusive\黑豹2 (2022) {tmdb-505642}
```
