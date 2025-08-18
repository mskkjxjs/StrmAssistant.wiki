1. 魔改可能在某些定制的`Linux`系统上失败，比如群晖套件版，以下是错误日志。因群晖系统限制，每次重启后须运行`sudo mount -o remount,exec /tmp`后再启动Emby套件，插件的魔改功能才能启用，具体看 https://github.com/sjtuross/StrmAssistant/issues/6 解决。

```
2024-09-12 23:56:04.908 Debug Strm Assistant: Patch FFmpeg ResourcePool Failed by Harmony
2024-09-12 23:56:04.908 Debug Strm Assistant: /tmp/mm-exhelper.so.WV5XqM.so: cannot open shared object file: No such file or directory
2024-09-12 23:56:04.908 Debug Strm Assistant:    at HarmonyLib.PatchFunctions.UpdateWrapper(MethodBase original, PatchInfo patchInfo)
   at HarmonyLib.PatchProcessor.Patch()
   at HarmonyLib.Harmony.Patch(MethodBase original, HarmonyMethod prefix, HarmonyMethod postfix, HarmonyMethod transpiler, HarmonyMethod finalizer)
   at StrmAssistant.EnableImageCapture.PatchResourcePool()
```

2. 某些封装不规范，或者编码特殊，或者损坏的视频，ffprobe无法提取媒体信息，这会导致计划任务重复处理。

3. 线程数过高且内存太小会导致Emby重启，有网友在1GB内存系统中遇到此问题，增加到2GB问题消失。
