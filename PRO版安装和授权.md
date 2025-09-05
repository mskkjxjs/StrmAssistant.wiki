### 安装说明

1. 自[这里](https://github.com/sjtuross/StrmAssistant.Releases/releases/latest)下载 `StrmAssistantPro.dll` 放入Emby配置目录下的 `plugins` 目录中
2. 授权文件放入`plugins/configurations`目录中
3. 检查dll和授权文件的权限以及所有者与同目录其他文件一致
4. 如果存在，必须删除社区版`StrmAssistant.dll`，原有插件配置可重用
5. 重启Emby至插件页面检查版本和设置
6. 常规注意事项以及更新，请参看社区版的[安装和更新](Home)

**注意**：`amilys/embyserver`镜像内置社区版，不能与Pro的dll共存，请下载[占位空壳dll](https://github.com/sjtuross/StrmAssistant.Releases/blob/main/stub/StrmAssistant.zip) (仅3.5KB) 与`StrmAssistantPro.dll`一起放入plugins目录，这样既可避免共存问题，又不会影响Pro之后的自动更新。

### 关于授权

1. 访问`http://你的IP:8096/emby/system/info/public`获取系统信息如下

```
{"LocalAddresses":[],"RemoteAddresses":[],"ServerName":"EMBY-PCGAME","Version":"4.9.0.50","Id":"48a3cda0a9464611901ad10049cfa649"}
```

2. 对应的授权文件名则为`48a3cda0a9464611901ad10049cfa649.lic`且跟文件中的id一致，授权文件不可修改。
3. PRO版永久授权绑定一个Emby安装实例，配置迁移不影响。如果重新安装，恢复`data/device.txt`的内容为授权id即可，它是唯一的。多个Emby安装实例不可重复，有黑名单机制作废授权。

### PRO的功能

1. 持续维护和优化现有功能，适配最新的Emby测试版
2. [提取 ISO 媒体信息](提取-ISO-媒体信息)
3. 本地TMDB - [构建本地元数据刮削源](构建本地元数据刮削源)
4. [豆瓣辅助刮削](豆瓣辅助刮削)
5. 支持音乐持久化json，可恢复专辑，艺术家以及内嵌封面
6. 代理支持"刮削白名单"和"全局代理"模式
7. [自定义本地发现地址](代理服务器-(Proxy-Server)#附加功能)，可设置为本地反代地址
8. 为Strm优化OpenSubtitles搜索和下载字幕
9. 中文搜索增强支持搜索词转换，主要用于Apple TV语音搜索
10. 中文搜索增强支持[结巴中文分词](https://github.com/sjtuross/StrmAssistant/wiki/中文搜索增强#结巴分词)
11. 视频截图增强支持后处理，可自动生成16:9的背景图
12. 支持各媒体库自定义片头声纹探测时长
13. 并行计算提升声纹处理的性能，尽可能最大化利用CPU
14. 支持基于标签或关键字的黑名单机制，适用于媒体信息，声纹和BIF提取
15. 支持对分布在不同媒体库的多版本分开记录播放进度 - [多版本增强](https://github.com/sjtuross/StrmAssistant/wiki/多版本增强)
16. 按偏好美化显示多版本（基于媒体信息或强制文件全名）
17. 更多UI功能
    1. 电视节目可显示总集数而非未观看数
    2. 在电视节目页面显示合集时，同时考虑季的合集归属
    3. 按从新到旧显示日志
    4. 合集项目变更通知
    5. 媒体元数据更新通知
    6. 媒体图像更新通知
    7. 快捷菜单支持删除个别重复或分裂的演员
    8. 快捷菜单支持多选清除章节图
