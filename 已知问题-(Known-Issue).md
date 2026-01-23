1. Emby 4.8 arm64或mac平台，若遇到如下崩溃日志，可设置环境变量`DOTNET_TieredCompilation=0`解决。因各种安装环境和方式不同，请询问AI正确有效的设置方式。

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

2. [PRO版已解决]魔改可能在某些定制的`Linux`系统上失败，比如群晖套件版，以下是错误日志。因群晖系统限制，每次重启后须运行`sudo mount -o remount,exec /tmp`后再启动Emby套件，插件的魔改功能才能启用，具体看 https://github.com/sjtuross/StrmAssistant/issues/6 解决。

```
2024-09-12 23:56:04.908 Debug Strm Assistant: Patch FFmpeg ResourcePool Failed by Harmony
2024-09-12 23:56:04.908 Debug Strm Assistant: /tmp/mm-exhelper.so.WV5XqM.so: cannot open shared object file: No such file or directory
2024-09-12 23:56:04.908 Debug Strm Assistant:    at HarmonyLib.PatchFunctions.UpdateWrapper(MethodBase original, PatchInfo patchInfo)
   at HarmonyLib.PatchProcessor.Patch()
   at HarmonyLib.Harmony.Patch(MethodBase original, HarmonyMethod prefix, HarmonyMethod postfix, HarmonyMethod transpiler, HarmonyMethod finalizer)
   at StrmAssistant.EnableImageCapture.PatchResourcePool()
```

3. 某些封装不规范，或者编码特殊，或者损坏的视频，ffprobe无法提取媒体信息，这会导致计划任务重复处理。

4. 线程数过高且内存太小会导致Emby重启，有网友在1GB内存系统中遇到此问题，增加到2GB问题消失。
