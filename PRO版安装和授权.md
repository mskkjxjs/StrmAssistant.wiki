### 安装说明

1. 自[这里](https://github.com/sjtuross/StrmAssistant.Releases/releases)下载 `StrmAssistantPro.dll` 放入Emby配置目录下的 `plugins` 目录中
2. 授权文件放入`plugins/configurations`目录中
3. 检查dll和授权文件的权限以及所有者与同目录其他文件一致
4. 若有则删除社区版文件`StrmAssistant.dll`，插件配置可重用
5. 重启Emby至插件页面检查版本和设置
6. 其他注意事项以及更新，请参看社区版的[安装和更新](Home)

### 关于授权

1. 访问`http://你的IP:8096/emby/system/info/public`获取系统信息如下

```
{"LocalAddresses":[],"RemoteAddresses":[],"ServerName":"EMBY-PCGAME","Version":"4.9.0.50","Id":"48a3cda0a9464611901ad10049cfa649"}
```

2. 对应的授权文件名则为`48a3cda0a9464611901ad10049cfa649.lic`且跟文件中的id一致
3. PRO版永久授权绑定一个Emby安装实例，配置迁移不影响
