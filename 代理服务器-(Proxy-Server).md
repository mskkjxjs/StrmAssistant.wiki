## 用途

Emby服务器所有对外HTTP请求使用代理服务器，包括刮削请求，插件商店等等。可避免在NAS上安装透明代理，比如群晖套件用户。

![image](https://github.com/user-attachments/assets/9ecc1855-3094-4bc3-8f42-73f2d2425cd8)

## 说明

1. 支持用户名密码验证，代理服务器地址格式为：`http[s]://[<username>:<password>@]<host>:<port>`
2. 插件不做分流，对于Strm中本地http的地址，请在代理服务器配置分流规则
3. 关于代理检测，以下任意一个请求在999毫秒内返回204响应即可

> http://www.gstatic.com/generate_204
>
> http://www.google.com/generate_204

4. 代理服务器启用、关闭或变更须重启才能彻底生效
