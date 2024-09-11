1. 通过Emby即非本插件刷新元数据，会导致Strm已有的视频信息丢失，片头片尾标记失效。这属于Emby的已知问题或设计如此，以下帖子均反馈过此问题。

* https://emby.media/community/index.php?/topic/110725-manually-backup-and-restore-media-info-for-strm-files/
* https://emby.media/community/index.php?/topic/110525-plugin-chapter-editor-chapterapi/page/3/#comment-1166591

如果扫库后已有视频信息丢失，建议关闭元数据保存`nfo`选项。

![image](https://github.com/user-attachments/assets/27b6021c-8134-4288-a155-cab0f0d08486)

2. Strm视频截图不支持`ARM`平台，多线程视频截图不支持`ARM`平台，等待上游魔改平台支持 https://github.com/MonoMod/MonoMod/issues/90

3. (已解决) 媒体库范围的路径判断基于`StartsWith`，当选择的媒体库路径为`/ABC`时，会同时包含路径为`/ABCD`的媒体库。

4. 某些封装不规范或者损坏的视频Emby无法提取媒体信息，这会导致计划任务重复处理。

5. (已解决) 在某些CPU平台运行时，线程数过高会导致Emby重启。开发时也偶遇以下异常有关，从`Stack Trace`来看，可能跟`InfuseSync`插件有冲突，**经网友确认卸载`InfuseSync`之后问题消失**。

```
System.AccessViolationException
  HResult=0x80004003
  Message=Attempted to read or write protected memory. This is often an indication that other memory is corrupt.
  Source=<Cannot evaluate the exception source>
  StackTrace:
<Cannot evaluate the exception stack trace>
```
```
 	[Managed to Native Transition]	
>	EmbyServer.dll!SQLitePCLEx.SQLite3Provider_sqlite3.SQLitePCLEx.ISQLite3Provider.sqlite3_prepare_v2(SQLitePCLEx.sqlite3 db, System.ReadOnlySpan<byte> sql, out System.IntPtr stm, out System.ReadOnlySpan<byte> tail) Line 689	C#
 	SQLitePCLRawEx.core.dll!SQLitePCLEx.raw.sqlite3_prepare_v2(SQLitePCLEx.sqlite3 db, System.ReadOnlySpan<byte> sql, out SQLitePCLEx.sqlite3_stmt stmt, out System.ReadOnlySpan<byte> tail)	Unknown
 	SQLitePCLRawEx.core.dll!SQLitePCLEx.raw.sqlite3_prepare_v2(SQLitePCLEx.sqlite3 db, string sql, out SQLitePCLEx.sqlite3_stmt stmt, out System.ReadOnlySpan<byte> sp_tail)	Unknown
 	SQLitePCL.pretty.dll!SQLitePCL.pretty.SQLiteDatabaseConnection.PrepareStatement(string sql, out System.ReadOnlySpan<byte> tail)	Unknown
 	SQLitePCL.pretty.dll!SQLitePCL.pretty.DatabaseConnection.PrepareStatement(SQLitePCL.pretty.IDatabaseConnection This, string sql)	Unknown
 	InfuseSync!InfuseSync.Storage.Db.HasCheckpoints()	Unknown
 	InfuseSync!InfuseSync.EntryPoints.LibrarySyncManager.ItemUpdated(object sender, MediaBrowser.Controller.Library.ItemChangeEventArgs e)	Unknown
 	Emby.Server.Implementations.dll!Emby.Server.Implementations.Library.LibraryManager.UpdateItems(System.Collections.Generic.List<MediaBrowser.Controller.Entities.BaseItem> items, MediaBrowser.Controller.Entities.BaseItem parent, MediaBrowser.Controller.Library.ItemUpdateType updateReason, bool setDateLastSaved, bool saveMetadata, MediaBrowser.Controller.Providers.MetadataRefreshOptions metadataRefreshOptions, System.Threading.CancellationToken cancellationToken)	Unknown
 	Emby.Server.Implementations.dll!Emby.Server.Implementations.Library.LibraryManager.UpdateItem(MediaBrowser.Controller.Entities.BaseItem item, MediaBrowser.Controller.Entities.BaseItem parent, MediaBrowser.Controller.Library.ItemUpdateType updateReason, MediaBrowser.Controller.Providers.MetadataRefreshOptions metadataRefreshOptions)	Unknown
 	MediaBrowser.Controller.dll!MediaBrowser.Controller.Entities.BaseItem.UpdateToRepository(MediaBrowser.Controller.Library.ItemUpdateType updateReason, MediaBrowser.Controller.Entities.BaseItem parent, MediaBrowser.Controller.Providers.MetadataRefreshOptions metadataRefreshOptions)	Unknown
 	MediaBrowser.Controller.dll!MediaBrowser.Controller.Entities.BaseItem.UpdateToRepository(MediaBrowser.Controller.Library.ItemUpdateType updateReason, MediaBrowser.Controller.Providers.MetadataRefreshOptions metadataRefreshOptions)	Unknown
 	Emby.Providers.dll!Emby.Providers.Manager.MetadataService<MediaBrowser.Controller.Entities.TV.Episode, MediaBrowser.Controller.Providers.EpisodeInfo>.SaveItem(MediaBrowser.Controller.Providers.MetadataResult<MediaBrowser.Controller.Entities.TV.Episode> result, bool isFirstRefresh, MediaBrowser.Model.Configuration.LibraryOptions libraryOptions, MediaBrowser.Controller.Library.ItemUpdateType reason, MediaBrowser.Controller.Providers.IDirectoryService directoryService, MediaBrowser.Controller.Providers.MetadataRefreshOptions metadataRefreshOptions, System.Threading.CancellationToken cancellationToken)	Unknown
 	Emby.Providers.dll!Emby.Providers.Manager.MetadataService<MediaBrowser.Controller.Entities.TV.Episode, MediaBrowser.Controller.Providers.EpisodeInfo>.RefreshMetadata(MediaBrowser.Controller.Entities.BaseItem item, MediaBrowser.Controller.Providers.MetadataRefreshOptions refreshOptions, MediaBrowser.Controller.Entities.BaseItem[] collectionFolders, MediaBrowser.Model.Configuration.LibraryOptions libraryOptions, System.Threading.CancellationToken cancellationToken)	Unknown
 	[Resuming Async Method]	
 	System.Private.CoreLib.dll!System.Threading.ExecutionContext.RunInternal(System.Threading.ExecutionContext executionContext, System.Threading.ContextCallback callback, object state)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncTaskMethodBuilder<MediaBrowser.Controller.Library.ItemUpdateType>.AsyncStateMachineBox<Emby.Providers.Manager.MetadataService<MediaBrowser.Controller.Entities.TV.Episode, MediaBrowser.Controller.Providers.EpisodeInfo>.<RefreshMetadata>d__10>.MoveNext(System.Threading.Thread threadPoolThread)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.TaskAwaiter.OutputWaitEtwEvents.AnonymousMethod__12_0(System.Action innerContinuation, System.Threading.Tasks.Task innerTask)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncMethodBuilderCore.ContinuationWrapper.Invoke()	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.AwaitTaskContinuation.RunOrScheduleAction(System.Action action, bool allowInlining)	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task.RunContinuations(object continuationObject)	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task.FinishContinuations()	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task<System.__Canon>.TrySetResult(System.__Canon result)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncTaskMethodBuilder<System.__Canon>.SetExistingTaskResult(System.Threading.Tasks.Task<System.__Canon> task, System.__Canon result)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncTaskMethodBuilder<Emby.Providers.Manager.RefreshResult>.SetResult(Emby.Providers.Manager.RefreshResult result)	Unknown
 	[Completed] Emby.Providers.dll!Emby.Providers.Manager.MetadataService<MediaBrowser.Controller.Entities.TV.Episode, MediaBrowser.Controller.Providers.EpisodeInfo>.RefreshWithProviders(MediaBrowser.Controller.Providers.MetadataResult<MediaBrowser.Controller.Entities.TV.Episode> metadata, MediaBrowser.Controller.Providers.EpisodeInfo id, MediaBrowser.Controller.Providers.MetadataRefreshMode metadataRefreshMode, bool replaceAllMetadata, MediaBrowser.Controller.Providers.MetadataRefreshOptions options, MediaBrowser.Controller.Entities.BaseItem[] collectionFolders, MediaBrowser.Model.Configuration.LibraryOptions libraryOptions, System.Collections.Generic.List<MediaBrowser.Controller.Providers.IMetadataProvider> providers, Emby.Providers.Manager.ItemImageProvider imageService, System.Threading.CancellationToken cancellationToken)	Unknown
 	System.Private.CoreLib.dll!System.Threading.ExecutionContext.RunInternal(System.Threading.ExecutionContext executionContext, System.Threading.ContextCallback callback, object state)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncTaskMethodBuilder<Emby.Providers.Manager.RefreshResult>.AsyncStateMachineBox<Emby.Providers.Manager.MetadataService<MediaBrowser.Controller.Entities.TV.Episode, MediaBrowser.Controller.Providers.EpisodeInfo>.<RefreshWithProviders>d__42>.MoveNext(System.Threading.Thread threadPoolThread)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.TaskAwaiter.OutputWaitEtwEvents.AnonymousMethod__12_0(System.Action innerContinuation, System.Threading.Tasks.Task innerTask)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncMethodBuilderCore.ContinuationWrapper.Invoke()	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.AwaitTaskContinuation.RunOrScheduleAction(System.Action action, bool allowInlining)	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task.RunContinuations(object continuationObject)	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task.FinishContinuations()	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task<System.__Canon>.TrySetResult(System.__Canon result)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncTaskMethodBuilder<System.__Canon>.SetExistingTaskResult(System.Threading.Tasks.Task<System.__Canon> task, System.__Canon result)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncTaskMethodBuilder<Emby.Providers.Manager.RefreshResult>.SetResult(Emby.Providers.Manager.RefreshResult result)	Unknown
 	[Completed] Emby.Providers.dll!Emby.Providers.Manager.MetadataService<MediaBrowser.Controller.Entities.TV.Episode, MediaBrowser.Controller.Providers.EpisodeInfo>.ExecuteRemoteProviders(MediaBrowser.Controller.Providers.MetadataResult<MediaBrowser.Controller.Entities.TV.Episode> temp, MediaBrowser.Model.Configuration.LibraryOptions libraryOptions, string logName, MediaBrowser.Controller.Providers.EpisodeInfo id, MediaBrowser.Controller.Providers.IRemoteMetadataProvider<MediaBrowser.Controller.Entities.TV.Episode, MediaBrowser.Controller.Providers.EpisodeInfo>[] providers, MediaBrowser.Controller.Providers.MetadataRefreshOptions options, System.Threading.CancellationToken cancellationToken)	Unknown
 	System.Private.CoreLib.dll!System.Threading.ExecutionContext.RunInternal(System.Threading.ExecutionContext executionContext, System.Threading.ContextCallback callback, object state)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncTaskMethodBuilder<Emby.Providers.Manager.RefreshResult>.AsyncStateMachineBox<Emby.Providers.Manager.MetadataService<MediaBrowser.Controller.Entities.TV.Episode, MediaBrowser.Controller.Providers.EpisodeInfo>.<ExecuteRemoteProviders>d__45>.MoveNext(System.Threading.Thread threadPoolThread)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.TaskAwaiter.OutputWaitEtwEvents.AnonymousMethod__12_0(System.Action innerContinuation, System.Threading.Tasks.Task innerTask)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncMethodBuilderCore.ContinuationWrapper.Invoke()	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.AwaitTaskContinuation.RunOrScheduleAction(System.Action action, bool allowInlining)	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task.RunContinuations(object continuationObject)	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task.FinishContinuations()	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task<System.__Canon>.TrySetResult(System.__Canon result)	Unknown
 	MovieDb!MovieDb.MovieDbEpisodeProvider.GetMetadata(MediaBrowser.Controller.Providers.RemoteMetadataFetchOptions<MediaBrowser.Controller.Providers.EpisodeInfo> options, System.Threading.CancellationToken cancellationToken)	Unknown
 	[Resuming Async Method]	
 	System.Private.CoreLib.dll!System.Threading.ExecutionContext.RunInternal(System.Threading.ExecutionContext executionContext, System.Threading.ContextCallback callback, object state)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncTaskMethodBuilder<MediaBrowser.Controller.Providers.MetadataResult<MediaBrowser.Controller.Entities.TV.Episode>>.AsyncStateMachineBox<MovieDb.MovieDbEpisodeProvider.<GetMetadata>d__4>.MoveNext(System.Threading.Thread threadPoolThread)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.TaskAwaiter.OutputWaitEtwEvents.AnonymousMethod__12_0(System.Action innerContinuation, System.Threading.Tasks.Task innerTask)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncMethodBuilderCore.ContinuationWrapper.Invoke()	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.AwaitTaskContinuation.RunOrScheduleAction(System.Action action, bool allowInlining)	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task.RunContinuations(object continuationObject)	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task.FinishContinuations()	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task<System.__Canon>.TrySetResult(System.__Canon result)	Unknown
 	MovieDb!MovieDb.MovieDbProviderBase.GetEpisodeInfo(string tmdbId, int seasonNumber, int episodeNumber, string language, MediaBrowser.Controller.Providers.IDirectoryService directoryService, System.Threading.CancellationToken cancellationToken)	Unknown
 	[Resuming Async Method]	
 	System.Private.CoreLib.dll!System.Threading.ExecutionContext.RunInternal(System.Threading.ExecutionContext executionContext, System.Threading.ContextCallback callback, object state)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncTaskMethodBuilder<MovieDb.MovieDbProviderBase.RootObject>.AsyncStateMachineBox<MovieDb.MovieDbProviderBase.<GetEpisodeInfo>d__21>.MoveNext(System.Threading.Thread threadPoolThread)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.TaskAwaiter.OutputWaitEtwEvents.AnonymousMethod__12_0(System.Action innerContinuation, System.Threading.Tasks.Task innerTask)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncMethodBuilderCore.ContinuationWrapper.Invoke()	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.AwaitTaskContinuation.RunOrScheduleAction(System.Action action, bool allowInlining)	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task.RunContinuations(object continuationObject)	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task.FinishContinuations()	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.Task<System.__Canon>.TrySetResult(System.__Canon result)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncTaskMethodBuilder<System.__Canon>.SetExistingTaskResult(System.Threading.Tasks.Task<System.__Canon> task, System.__Canon result)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncTaskMethodBuilder<MovieDb.MovieDbProviderBase.RootObject>.SetResult(MovieDb.MovieDbProviderBase.RootObject result)	Unknown
 	[Completed] Emby.Server.Implementations.dll!Emby.Common.Implementations.Serialization.JsonSerializer.DeserializeFromFileAsync<MovieDb.MovieDbProviderBase.RootObject>(string file)	Unknown
 	System.Private.CoreLib.dll!System.Threading.ExecutionContext.RunInternal(System.Threading.ExecutionContext executionContext, System.Threading.ContextCallback callback, object state)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncTaskMethodBuilder<MovieDb.MovieDbProviderBase.RootObject>.AsyncStateMachineBox<Emby.Common.Implementations.Serialization.JsonSerializer.<DeserializeFromFileAsync>d__9<MovieDb.MovieDbProviderBase.RootObject>>.MoveNext(System.Threading.Thread threadPoolThread)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.TaskAwaiter.OutputWaitEtwEvents.AnonymousMethod__12_0(System.Action innerContinuation, System.Threading.Tasks.Task innerTask)	Unknown
 	System.Private.CoreLib.dll!System.Runtime.CompilerServices.AsyncMethodBuilderCore.ContinuationWrapper.Invoke()	Unknown
 	System.Private.CoreLib.dll!System.Threading.Tasks.AwaitTaskContinuation.System.Threading.IThreadPoolWorkItem.Execute()	Unknown
 	System.Private.CoreLib.dll!System.Threading.ThreadPoolWorkQueue.Dispatch()	Unknown
 	System.Private.CoreLib.dll!System.Threading.PortableThreadPool.WorkerThread.WorkerThreadStart()	Unknown
 	System.Private.CoreLib.dll!System.Threading.Thread.StartCallback()	Unknown
 	[Async Call Stack]	
 	[Async] MediaBrowser.Controller.dll!MediaBrowser.Controller.Entities.BaseItem.RefreshMetadata(MediaBrowser.Controller.Providers.MetadataRefreshOptions options, MediaBrowser.Controller.Entities.BaseItem[] collectionFolders, MediaBrowser.Model.Configuration.LibraryOptions libraryOptions, System.Threading.CancellationToken cancellationToken)	Unknown
 	[Async] StrmAssistant!StrmAssistant.QueueManager.MediaInfoExtract_ProcessItemQueueAsync.AnonymousMethod__1()	Unknown
 	[Async] StrmAssistant!StrmAssistant.QueueManager.MediaInfoExtract_ProcessTaskQueueAsync.AnonymousMethod__0()	Unknown
 	[Async] System.Private.CoreLib.dll!System.Threading.Tasks.Task.Run	Unknown
```