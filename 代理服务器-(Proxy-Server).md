### 用途

Emby服务器所有对外HTTP请求使用代理服务器，包括刮削请求，插件商店等等。可避免在NAS上安装透明代理，比如群晖套件用户。

![image](https://github.com/user-attachments/assets/4613dad5-6317-4911-a3bf-addce4e3afcb)

### 说明

1. 支持用户名密码验证，代理服务器地址格式为：`http://user:pass@ip:port`
2. 关于代理检测，以下任意一个请求在2000毫秒内返回204响应即可

> http://www.gstatic.com/generate_204
>
> http://www.google.com/generate_204
>
> http://cp.cloudflare.com/generate_204

3. [PRO]默认启用"刮削白名单"模式，只代理以下域名

`*.mb3admin.com, *.embydata.com, *.emby.media, *.emby.tv, *.github.com, *.githubusercontent.com, *.themoviedb.org, *.tmdb.org, *.thetvdb.com, *.omdbapi.com, *.fanart.tv, *.anidb.net, *.anilist.co, *.anisearch.de, *.trakt.tv, *.opensubtitles.com, *.musicbrainz.org, *.theaudiodb.com, *.discogs.com, *.telegram.org, *.discord.com, *.wikidata.org`, `*.mdblist.com`, `*.introdb.app`, `*.theintrodb.org`

4. 全局代理模式仅不代理以下RFC1918私有网段地址，但不支持域名解析至这些地址。插件非分流工具，请在你的代理软件中配置分流规则。

`10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16`

5. 代理服务器启用、关闭和变更须重启才能彻底生效
6. 若代理服务器是HTTPS且无可信证书，可修改配置文件`Strm Assistant.json`中的隐藏参数为`"IgnoreCertificateValidation": true`

### 附加功能

1. [PRO]自定义本地发现地址

局域网中的客户端可能会通过UDP广播或者请求Emby的系统信息接口得到并使用默认8096端口的内网地址，导致不经意间走了非302反代播放。设置了自定义本地发现地址后，这些客户端就能自动得到你期望的入口地址。如果填入特殊关键字`BLOCKED`，则会禁用Emby服务端的UDP应答。

![image](https://github.com/user-attachments/assets/6a146b83-3e99-404e-a509-90e4aa402d49)

查看控制台可确认生效

![image](https://github.com/user-attachments/assets/c2bdcc3c-6fd6-4279-a9f6-7697d9ee8510)
