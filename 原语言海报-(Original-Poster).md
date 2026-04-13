### 功能

1. 支持所有图像类型的原语言海报
2. 解锁支持刮削含语言的fanart（剧照/背景图）
3. 附带支持读取`season00-poster.jpg`命名规范的特别篇的海报，可兼容其他刮削软件，Emby官方仅支持`season-specials-poster.jpg`
4. [PRO]支持跨多个图像刮削器优选原语言海报
5. [PRO]支持区分简中和繁中的海报和徽标

### 使用

打开魔改开关，媒体库设置中选择需要的图像获取器，支持`TMDB`, `TVDB`, `Fanart`原语言海报，然后刷新媒体元数据并勾选替换现有图像即可。

![image](https://github.com/user-attachments/assets/0567c44e-3844-4a26-9dbe-13050a6c6e45)

**注意**：

1. 如果媒体库设置指定了首选图像下载语言，如左图中文，还是第一优先级，没图才回退原语言。如果要完全原语言海报，此选项留空即可，如右图。
2. 入库时本地海报优先级更高，有了就不会去刮削原语言海报了。
3. [PRO]当启用了多个图像刮削器时，原语言优先由tmdb图像刮削器的数据决定，若没启用tmdb图像刮削器，则优先使用第一个图像刮削器的数据。

![image](https://github.com/user-attachments/assets/2aec9479-9c17-4535-9d0f-740414b9580f)
![image](https://github.com/user-attachments/assets/72c34080-1adc-422c-85c2-46c4f60fbd41)

4. [PRO]区分简中和繁中海报是基于tmdb的图像元数据，因有些繁中海报的语言在tmdb还是zh-CN，需改成zh-TW或者zh-HK才行，反之亦然。首次启用后，须重启一次生效。

### 效果

![image](https://github.com/user-attachments/assets/4011fce1-5b08-4af1-9c70-6b559cef8eef)
![image](https://github.com/user-attachments/assets/216fe8c8-fbc8-449f-a32e-97a4ff1bed63)

![image](https://github.com/user-attachments/assets/c80cf352-374b-44ef-aa05-fb849f898203)
![image](https://github.com/user-attachments/assets/c38d7686-b2eb-4b2b-a796-aa16a36ff271)

原语言季海报

![image](https://github.com/user-attachments/assets/e15502f3-54ee-41fb-baf2-e5ffa5b0d1f8)

分别来自`TMDB`, `TVDB`, `Fanart`的原语言海报

![image](https://github.com/user-attachments/assets/6bee4d88-d30e-4b92-b1f5-cd4ec6ae614a)
![image](https://github.com/user-attachments/assets/9b19df1c-0746-4b06-b1ba-3943507373fc)
![image](https://github.com/user-attachments/assets/94593c8b-7456-44b7-94a5-334fe5d9bc3a)

解锁支持含语言的背景图（剧照），官方默认是刮削不到这个片的这个图的。

![image](https://github.com/user-attachments/assets/5b032d54-b9ba-42ab-a355-75914154d14c)
![image](https://github.com/user-attachments/assets/aa507285-b24f-45be-b229-dfb9085b6f50)

支持区分简中和繁中的海报和徽标

![image](https://github.com/user-attachments/assets/8e8d4dc4-4bd6-43ef-9954-17692ab78e70)
