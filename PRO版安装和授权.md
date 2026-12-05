### 更新通道

| 通道 | 支持范围 | 下载 |
|---|---|---|
| R410 | `4.8.5.0` - `4.10.3.0` 全范围，以及至 `4.11.0.13` 的测试版 | [下载](https://github.com/sjtuross/StrmAssistant.Releases/releases/latest) |
| R411 | `4.11.0.19` - `4.11.0.22` 的测试版 | [下载](https://github.com/sjtuross/StrmAssistant.Releases/releases/tag/r411) |

### 安装说明

1. 下载`StrmAssistantPro.dll`后放入Emby配置目录下的`plugins`目录中
2. 授权文件放入`plugins/configurations`目录中
3. 检查dll和授权文件的权限以及所有者与同目录其他文件一致
4. 确保系统时间准确，时区不限
5. 如果存在，必须删除社区版`StrmAssistant.dll`，原有插件配置可重用
6. 重启Emby至插件页面检查版本和设置
7. 关于更新、卸载和日志，请参看[主页](Home)

**注意**：

1. Emby 4.9 win平台，若要使用中文搜索增强，须替换`%appdata%\Emby-Server\system\sqlite3.dll`为神医自编译版，从[这里](https://github.com/sjtuross/StrmAssistant.Releases/blob/main/sqlite/win_x64/sqlite-dll-win-x64-3490200-hardened.zip)下载解压。

2. `amilys/embyserver`镜像可能内置社区版，不能与Pro的dll共存，请下载[占位空壳dll](https://github.com/sjtuross/StrmAssistant.Releases/blob/main/stub/StrmAssistant.zip) (仅3.5KB) 与`StrmAssistantPro.dll`一起放入plugins目录，这样既可避免共存问题，又不会影响Pro之后的自动更新。

3. Emby 4.8 arm64以及mac平台的所有Emby版本，若遇到如下崩溃日志或偶发的魔改失败，可设置环境变量`DOTNET_TieredCompilation=0`解决。因各种安装环境和方式不同，请询问AI正确有效的设置方式。

<details>
<summary>点击查看崩溃日志</summary>

```
Operating system: Linux version 6.8.0-1027-oracle (buildd@bos03-arm64-047) (aarch64-linux-gnu-gcc-13 (Ubuntu 13.3.0-6ubuntu2~24.04) 13.3.0, GNU ld (GNU Binutils for Ubu
Framework: .NET 6.0.36
OS/Process: arm64/arm64
System.ComponentModel.Win32Exception: System.ComponentModel.Win32Exception (12): Cannot allocate memory
   at MonoMod.Core.Platforms.Systems.LinuxSystem.ProtectRWX(IntPtr addr, IntPtr size)
   at MonoMod.Core.Platforms.Systems.LinuxSystem.PatchData(PatchTargetKind patchKind, IntPtr patchTarget, ReadOnlySpan`1 data, Span`1 backup)
   at MonoMod.Core.Platforms.SimpleNativeDetour.UndoCore(Boolean disposing) 
   at MonoMod.Core.Platforms.SimpleNativeDetour.Dispose(Boolean disposing)
   at MonoMod.Core.Platforms.SimpleNativeDetour.Finalize()
```

</details>

### 关于授权

1. 访问`http://你的IP:8096/emby/system/info/public`获取系统信息如下

```
{"LocalAddresses":[],"RemoteAddresses":[],"ServerName":"EMBY-PCGAME","Version":"4.9.0.50","Id":"48a3cda0a9464611901ad10049cfa649"}
```

2. 对应的授权文件则为`48a3cda0a9464611901ad10049cfa649.lic`且跟文件中的id一致，授权文件的内容和文件名均不可修改。
3. 永久授权仅代表授权本身没有使用期限，不代表作者有义务永久维护或更新插件，且不包含技术支持。

### 授权迁移

1. PRO版永久授权绑定一个Emby安装实例，配置迁移不影响。如果重新安装，恢复`data/device.txt`的内容为授权id即可，授权id就是授权文件名。

**注意**：`data/device.txt`中的id末尾切勿有换行，否则会造成Emby前端显示错乱

2. 多个Emby安装实例id不可重复，有黑名单机制作废授权。不再使用PRO版插件的Emby，建议删除`data/device.txt`后重启一次，Emby会自动重新生成一个id。

### [PRO版的功能](PRO版的功能)
