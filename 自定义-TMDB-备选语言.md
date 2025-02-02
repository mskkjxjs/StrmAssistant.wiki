### 功能

1. 可选择`TMDB`元数据备选语言，尽可能获得中文或日文元数据。解决简中标题被锁，或者刮削到非中非英的标题，保留官方把英语作为最后的备选语言。比如简中推荐选择`zh-SG`，繁中推荐选择`zh-HK`和`zh-TW`，当然也可以全选。设置立刻生效，只需刷新媒体元数据。
2. 回退之前优先查找中文别名`alternative_titles`
3. 演员非中文时会查找中文别名`also_known_as`，但不会走备选语言回退逻辑，因为实测没什么用，就不浪费请求了。
4. 如果媒体库设置或者高级设置中的首选元数据下载语言为简中，插件会自动把获取到的繁中转换为简中，包括标题，简介和演员名字。
5. 为剧集唯独2个没翻译的`Genre`在刮削时自动做了中文映射：Sci-Fi & Fantasy -> 科幻奇幻，War & Politics -> 战争政治
6. 使用`api.tmdb.org`替代地址，无需科学或代理即可访问。

![image](https://github.com/user-attachments/assets/58855e82-ea19-4de1-b5df-eaec6c6fc8b6)

注意：这是一个动态魔改功能，暂不支持`ARM`平台，`MovieDb.dll`插件升级后也可继续使用。暂时是全局生效。

### 效果
![image](https://github.com/user-attachments/assets/ca3c505d-ceb1-4f4b-ae52-6d0a958d54d2)
![image](https://github.com/user-attachments/assets/35e71790-6cb3-40dd-a317-85b896b5c75f)

![image](https://github.com/user-attachments/assets/5a6b36a5-9e3a-4e98-8315-6aa19f299f9b)
![image](https://github.com/user-attachments/assets/eb3d7b1f-d2bd-4450-ab2a-fe7566b61099)

![image](https://github.com/user-attachments/assets/5be49899-37a2-41ed-8079-76d5db9c5c9a)
![image](https://github.com/user-attachments/assets/b51dc4cd-46a8-46f1-ae52-ea25e06343dc)

![image](https://github.com/user-attachments/assets/a7a10c5f-62bf-4b7f-a253-df6d6bee594a)
![image](https://github.com/user-attachments/assets/40f52497-993b-458c-83b3-8b69d935fa6f)

![image](https://github.com/user-attachments/assets/70a7d29e-6e6f-4db9-9505-35911a2f00f4)

### 缓存

Emby TMDB元数据默认缓存6小时，如有问题可手工清除以下目录的内容。
```
config/cache/tmdb-movies2/
```
```
config/cache/tmdb-tv/
```
