1. Emby 4.8 arm64以及mac平台的所有Emby版本，若遇到如下崩溃日志或偶发的魔改失败，可设置环境变量`DOTNET_TieredCompilation=0`解决。因各种安装环境和方式不同，请询问AI正确有效的设置方式。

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

2. [PRO]开启"简繁混搜"后，搜索会同时匹配简体与繁体写法，搜索结果更完整。但由于SQLite FTS存在性能瓶颈，在较大的媒体库中可能导致搜索明显变慢，并增加CPU利用率。如果遇到搜索卡顿，可暂时关闭此选项；如需使用繁体字搜索，可改用"繁体转简体中文"，性能开销小很多。

3. 某些封装不规范，或者编码特殊，或者损坏的视频，ffprobe无法提取媒体信息，这会导致计划任务重复处理。

4. 线程数过高且内存太小会导致Emby重启，有网友在1GB内存系统中遇到此问题，增加到2GB问题消失。
