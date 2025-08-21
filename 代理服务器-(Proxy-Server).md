### 用途

Emby服务器所有对外HTTP请求使用代理服务器，包括刮削请求，插件商店等等。可避免在NAS上安装透明代理，比如群晖套件用户。

![image](https://github.com/user-attachments/assets/9ecc1855-3094-4bc3-8f42-73f2d2425cd8)

### 说明

1. 支持用户名密码验证，代理服务器地址格式为：`http[s]://[<username>:<password>@]<host>:<port>`
2. 不代理以下RFC1918私有网段地址，但不支持域名解析至这些地址。插件非分流工具，请在你的代理软件中配置分流规则。
* 10.0.0.0/8
* 172.16.0.0/12
* 192.168.0.0/16
3. 关于代理检测，以下任意一个请求在2000毫秒内返回204响应即可

> http://www.gstatic.com/generate_204
>
> http://www.google.com/generate_204
>
> http://cp.cloudflare.com/generate_204

4. 代理服务器启用、关闭或变更须重启才能彻底生效
5. 若代理服务器是HTTPS且无可信证书，可修改配置文件中的隐藏参数为`"IgnoreCertificateValidation": true`
