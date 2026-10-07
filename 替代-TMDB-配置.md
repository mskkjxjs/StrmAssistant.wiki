### 用途

主要用于免代理刮削`TMDB`，国内大部分地区`https://api.tmdb.org`是可免代理访问的。一般来说，默认的图像地址`https://image.tmdb.org`也可免代理访问，但有些地区可能会受到干扰，导致图片刮削不出来。这种情况可以：

1. 自建`TMDB`反代，参考https://github.com/imaliang/tmdb-proxy
2. 利用公共免费的图像CDN服务[https://images.weserv.nl](https://images.weserv.nl)，替代图像地址填入https://wsrv.nl/?url=https://image.tmdb.org

![image](https://github.com/user-attachments/assets/26aa332d-65e2-4a6f-87a7-a08dc869db81)

### 隐藏功能

启用替代tmdb配置后，全局启用http gzip，刮削api流量可减半，仅4.9.0.37及之后有效。如果遇到gzip相关的问题，比如AniDB刮削请求失败，可手工修改配置文件`configurations/Strm Assistant.json`中的配置项为`"EnableAutomaticDecompression": false`，重启Emby生效。
