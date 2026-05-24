### 问题

1. 相同的视频或音频会被不同的用户重复提取媒体信息，造成资源浪费，特别是网盘场景。
2. 媒体信息提取在Emby本机运行，如果本机性能较弱，插件多线程的能力受限，也会影响其它常规操作的使用体验。

### 集中共享方案

中央服务应用收集视频或音频的哈希值和媒体信息json，调度所有用户"提取媒体信息"的请求，执行提取、恢复、收集媒体信息等操作，以实现不同用户之间共享媒体信息。在这个流程中，插件的作用是提供接口`POST /Items/SyncMediaInfo`，按以下规则处理。Id和Path为url参数，Id优先，支持基于Path查询Id，注意Path需url编码。

1. POST请求体为空时，Id对应的媒体无媒体信息，执行真实的媒体信息提取，并返回json
2. POST请求体为json时，Id对应的媒体无媒体信息，直接恢复媒体信息，并返回json
3. 若id对应的媒体已有媒体信息，直接生成json并返回，即本地数据优先原则
4. 无论是来自请求的json还是返回的json，都会清除外挂字幕和片头片尾的信息
5. 若来自请求的json无大小和时长，或者真实提取媒体信息失败，都会返回空的json
6. 若启用了恢复模式，不会做真实的媒体信息提取
7. 该请求不会做视频截图，但支持提取音频的内嵌封面

![image](https://github.com/user-attachments/assets/718e3f74-90e5-4163-aede-9b4bd0bd6e20)

**注意**：

1. 如果基于Id或Path找不到媒体，或者不是视频或音频，http响应为400 Bad Request
2. 如果无媒体信息，比如提取失败，http响应为200 OK，但响应体的内容为空数组`[]`
3. Path是指Emby中媒体文件的路径，编辑元数据可查看，以下为示例请求

```
http://localhost:8096/emby/Items/SyncMediaInfo?Path=%2Fmnt%2Fmedia%2Fmovie%2FF1%EF%BC%9A%E7%8B%82%E9%A3%99%E9%A3%9E%E8%BD%A6%20%282025%29%20%7Btmdb-911430%7D%2FF1%EF%BC%9A%E7%8B%82%E9%A3%99%E9%A3%9E%E8%BD%A6.F1.The.Movie.2025.2160p.WEB-DL.DDP5.1.Atmos.H265.HDR.DV-DIY%40HDSWEB.strm&api_key=dae561d4567c49d2994669596d2e8f01
```

![image](https://github.com/user-attachments/assets/246cf134-ca63-4b2b-82bc-dbf074b9054a)

### 负载均衡方案

利用一个本地封装器rffmpeg，通过ssh在远程服务器或docker中执行ffprobe命令，支持多个节点负载均衡。媒体真实路径须在节点中可访问，没有路径转换的功能。

相关文件可从 https://github.com/sjtuross/StrmAssistant.Releases/tree/main/rffmpeg 下载。

#### Emby服务端

以docker为例，`/config`为映射的Emby配置目录，说明配置步骤。更好地理解架构，了解功能和设置，请阅读 https://github.com/joshuaboniface/rffmpeg 项目的相关文档。

1. 下载放入rffmpeg并设置可执行权限，然后创建软链接`ln -s ./rffmpeg ffprobe`和`ln -s ./rffmpeg ffmpeg`（Windows上的创建命令为`mklink ffprobe.exe rffmpeg.exe`和`mklink rffmpeg.exe rffmpeg.exe`）
2. 在宿主机上创建ssh公私钥`ssh-keygen -t rsa -b 4096 -f ./id_rsa -N "" && cat ./id_rsa.pub >> ./authorized_keys`，私钥id_rsa放入`/config/bin`目录中，并设置600权限
3. 下载放入配置文件rffmpeg.yaml，一般只需调整id_rsa的真实路径，按本示例即为`/config/bin/id_rsa`
4. 下载放入静态ssh二进制（win/mac不需要）
5. 进入docker控制台，运行`./rffmpeg status`初始化数据库和日志文件，运行`./rffmpeg add -w 1 -n ubuntu-focal 192.168.1.132`添加节点，支持添加多个节点

```
cd /config/bin

/config/bin # ls -l
total 13270
lrwxrwxrwx    1 bin      bin              9 Feb 21 23:31 ffmpeg -> ./rffmpeg
lrwxrwxrwx    1 bin      bin              9 Feb 21 23:31 ffprobe -> ./rffmpeg
-rw-------    1 bin      bin           1702 Feb 21 20:30 id_rsa
drwxr-xr-x    1 bin      bin              4 Feb 27 15:50 logs
-rwxr-xr-x    1 bin      bin       12030114 Feb 27 04:14 rffmpeg
-rwxr-xr-x    1 bin      bin           4096 Feb 22 13:30 rffmpeg.db
-rwxr-xr-x    1 bin      bin          32768 Feb 27 15:50 rffmpeg.db-shm
-rwxr-xr-x    1 bin      bin         296672 Feb 22 16:33 rffmpeg.db-wal
-rwxr-xr-x    1 bin      bin           2769 Feb 27 12:28 rffmpeg.yaml
-rwxr-xr-x    1 bin      bin        1010580 Feb 22 09:07 ssh

/config/bin # ./rffmpeg add -w 1 -n ubuntu-focal 192.168.1.132
Feb 27 16:08:05 INF database in use: sqlite
Feb 27 16:08:05 INF succesfully added host

/config/bin # ./rffmpeg status
Feb 27 16:08:32 INF database in use: sqlite
Feb 27 16:08:32 INF Outputting status of hosts
Servername    Hostname       ID  Weight  State  Active Commands
ubuntu-jammy  192.168.1.56   1   1       idle   N/A
ubuntu-focal  192.168.1.132  2   1       idle   N/A
```

#### 安装节点

以docker compose为例创建节点，准备以下文件结构，`.ssh`目录中放入上述步骤中生成的`authorized_keys`文件，设置`.ssh`目录权限为700，`authorized_keys`文件权限为600

```
├── [-rw-r--r--]  docker-compose.yml
└── [drwx------]  .ssh
    └── [-rw-------]  authorized_keys
```

运行`docker compose up -d`即可

```
services:
  rffmpeg-worker:
    image: ghcr.io/sjtuross/rffmpeg-worker:latest
    container_name: rffmpeg-worker
    network_mode: bridge
    ports:
      - "2222:22"
    environment:
      SSH_USER: emby
      SSH_UID: 1000
      SSH_GID: 1000
    volumes:
      - ./.ssh:/host_ssh:ro
    restart: unless-stopped
```

以上配置只能支持ffprobe即媒体信息提取，若需要分布式视频截图，片头声纹提取，以下为进阶设置说明。

#### 安装节点（进阶）

1. 使用群友构建的worker镜像 https://hub.docker.com/r/bxgms/rffmpeg-worker-vulkan 支持Dobly Vision以及ISO视频截图
2. NFS共享Emby配置目录中的temp目录，比如Emby所在的宿主机为192.168.1.202，配置目录为`/mnt/user/appdata/embyserver`，需要共享的temp目录即为`/mnt/user/appdata/embyserver/cache/temp`，以下为NFS共享示例。另外此Emby为docker，内部映射的temp目录路径为`/config/cache/temp`

```
cat /etc/exports
/mnt/user/appdata/embyserver/cache/temp 192.168.1.0/24(rw,sync,no_subtree_check,no_root_squash)
```

3. 如下docker compose所示，以docker卷的形式挂载以上NFS共享至worker内部，注意SSH_UID和SSH_GID须跟Emby的运行用户身份一致，此挂载路径`/config/cache/temp`须跟Emby实际访问路径一致，比如Emby docker内的路径，目的是确保temp目录可同时被worker和Emby读写。
4. 设置环境变量VK_ICD_FILENAMES用于启用Vulkan的CPU模拟模式，x64设置为`/usr/share/vulkan/icd.d/lvp_icd.x86_64.json`，arm64设置为`/usr/share/vulkan/icd.d/lvp_icd.aarch64.json`
5. 分布式片头声纹提取需同时满足`chromaprint: True`和`rffmpeg backend: True`，可通过以下自定义ffmpeg自检日志确认。

```
services:
  rffmpeg-worker:
    image: bxgms/rffmpeg-worker-vulkan:trixie-mesa23.2.1
    container_name: rffmpeg-worker
    network_mode: bridge
    ports:
      - "2222:22"
    environment:
      SSH_USER: emby
      SSH_UID: 99
      SSH_GID: 100
      VK_ICD_FILENAMES: /usr/share/vulkan/icd.d/lvp_icd.x86_64.json
    volumes:
      - ./.ssh:/host_ssh:ro
      - emby-temp:/config/cache/temp
    restart: unless-stopped

volumes:
  emby-temp:
    driver: local
    driver_opts:
      type: nfs4
      o: addr=192.168.1.56,rw,soft,timeo=10,retrans=2
      device: ":/mnt/user/appdata/embyserver/cache/temp"
```

#### 测试验证

回到Emby服务端，进入docker控制台，运行`./ffprobe -version`命令，即可获得如下来自节点的输出结果。配置文件rffmpeg.yaml中可启用debug模式排查问题。

```
cd /config/bin

/config/bin # ./ffprobe -version
Feb 27 16:32:00 INF database in use: sqlite
Feb 27 16:32:00 INF starting rffmpeg args=-version as=./ffprobe
Feb 27 16:32:01 INF running command host=ubuntu-focal
ffprobe version cddd06f-7.1 Copyright (c) 2007-2025 the FFmpeg developers
built with gcc 12 (Debian 12.2.0-14+deb12u1)
configuration: --disable-debug --disable-doc --disable-ffplay --enable-ffmpeg --enable-ffprobe --enable-libsmbclient --enable-libbluray --enable-gpl --enable-version3 --enable-openssl --extra-version=7.1 --prefix=/usr/local
libavutil      59. 39.100 / 59. 39.100
libavcodec     61. 19.101 / 61. 19.101
libavformat    61.  7.101 / 61.  7.101
libavdevice    61.  3.100 / 61.  3.100
libavfilter    10.  5.100 / 10.  5.100
libswscale      8.  3.100 /  8.  3.100
libswresample   5.  3.100 /  5.  3.100
libpostproc    58.  3.100 / 58.  3.100
Feb 27 16:32:01 INF finished rffmpeg successfully
```

以下是Emby日志中插件的自检日志，点击查看。

<details>
<summary>自定义ffprobe自检日志</summary>

```
2026-03-29 00:25:43.548 Info Strm Assistant: Running custom ffprobe as user: emby
2026-03-29 00:25:43.550 Info Strm Assistant: ProcessRun 'ffprobe' Execute: /var/lib/emby/bin/ffprobe -version
2026-03-29 00:25:43.551 Debug Strm Assistant: ProcessRun 'ffprobe' Started.
2026-03-29 00:25:43.961 Info Strm Assistant: ProcessRun 'ffprobe' Process exited with code 0 - Succeeded
2026-03-29 00:25:43.963 Debug Strm Assistant: ffprobe stdout:
	ffprobe version 7.1.3-7.1.3 Copyright (c) 2007-2025 the FFmpeg developers
	built with gcc 14 (Debian 14.2.0-19)
	configuration: --disable-debug --disable-doc --disable-ffplay --enable-ffmpeg --enable-ffprobe --enable-libsmbclient --enable-libbluray --enable-gpl --enable-version3 --enable-openssl --enable-vulkan --enable-libplacebo --extra-version=7.1.3 --prefix=/usr/local
	libavutil      59. 39.100 / 59. 39.100
	libavcodec     61. 19.101 / 61. 19.101
	libavformat    61.  7.100 / 61.  7.100
	libavdevice    61.  3.100 / 61.  3.100
	libavfilter    10.  4.100 / 10.  4.100
	libswscale      8.  3.100 /  8.  3.100
	libswresample   5.  3.100 /  5.  3.100
	libpostproc    58.  3.100 / 58.  3.100
	
2026-03-29 00:25:43.963 Debug Strm Assistant: ffprobe stderr:
	Mar 29 00:25:43 INF database in use: sqlite
	Mar 29 00:25:43 INF starting rffmpeg args=-version as=/var/lib/emby/bin/ffprobe
	Mar 29 00:25:43 DBG trying host=ubuntu-focal
	Mar 29 00:25:43 DBG running ssh test
	Mar 29 00:25:43 DBG ssh test succeeded
	Mar 29 00:25:43 DBG selecting host as idle
	Mar 29 00:25:43 DBG found optimal host hostname=192.168.1.132 id=1 servername=ubuntu-focal
	Mar 29 00:25:43 INF running command host=ubuntu-focal
	Mar 29 00:25:43 DBG remote command="/var/lib/emby/bin/ssh -t -o ConnectTimeout=1 -o ConnectionAttempts=1 -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o ControlMaster=auto -o ControlPath=/tmp/ssh-%%r@%%h:%%p -o ControlPersist=300 -i /var/lib/emby/bin/id_rsa -p 2222 emby@192.168.1.132 /usr/local/bin/ffprobe -version"
	Pseudo-terminal will not be allocated because stdin is not a terminal.
	Mar 29 00:25:43 INF finished rffmpeg successfully
	
2026-03-29 00:25:43.965 Info Strm Assistant: Custom ffprobe supports bluray input protocol: True
2026-03-29 00:25:43.965 Info Strm Assistant: Custom ffprobe supports smb input protocol: True
2026-03-29 00:25:43.965 Info Strm Assistant: Custom ffprobe uses rffmpeg backend: True
```

</details>

<details>
<summary>自定义ffmpeg自检日志</summary>

```
2026-05-23 17:19:30.890 Info Strm Assistant: Running custom ffmpeg as user: emby
2026-05-23 17:19:30.890 Info Strm Assistant: ProcessRun 'ffmpeg' Execute: /var/lib/emby/bin/ffmpeg -init_hw_device vulkan=vulkan -filter_hw_device vulkan -f lavfi -i color=c=black:s=16x16:d=1 -vf "libplacebo" -f null -
2026-05-23 17:19:30.890 Debug Strm Assistant: ProcessRun 'ffmpeg' Started.
2026-05-23 17:19:32.433 Info Strm Assistant: ProcessRun 'ffmpeg' Process exited with code 0 - Succeeded
2026-05-23 17:19:32.433 Debug Strm Assistant: ffmpeg stdout:
	
2026-05-23 17:19:32.433 Debug Strm Assistant: ffmpeg stderr:
	May 23 17:19:30 INF database in use: sqlite
	May 23 17:19:30 INF starting rffmpeg args="-init_hw_device vulkan=vulkan -filter_hw_device vulkan -f lavfi -i color=c=black:s=16x16:d=1 -vf libplacebo -f null -" as=/var/lib/emby/bin/ffmpeg
	May 23 17:19:30 DBG trying host=ubuntu-focal
	May 23 17:19:30 DBG running ssh test
	May 23 17:19:31 DBG ssh test succeeded
	May 23 17:19:31 DBG selecting host as idle
	May 23 17:19:31 DBG found optimal host hostname=192.168.1.132 id=1 servername=ubuntu-focal
	May 23 17:19:31 INF running command host=ubuntu-focal
	May 23 17:19:31 DBG remote command="/var/lib/emby/bin/ssh -t -o ConnectTimeout=1 -o ConnectionAttempts=1 -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o ControlMaster=auto -o ControlPath=/tmp/ssh-%%r@%%h:%%p -o ControlPersist=300 -i /var/lib/emby/bin/id_rsa -p 2222 emby@192.168.1.132 /usr/local/bin/ffmpeg -init_hw_device vulkan=vulkan -filter_hw_device vulkan -f lavfi -i color=c=black:s=16x16:d=1 -vf libplacebo -f null -"
	Pseudo-terminal will not be allocated because stdin is not a terminal.
	ffmpeg version 7.1.3-7.1.3 Copyright (c) 2000-2025 the FFmpeg developers
	  built with gcc 14 (Debian 14.2.0-19)
	  configuration: --disable-debug --disable-doc --disable-ffplay --enable-ffmpeg --enable-ffprobe --enable-libsmbclient --enable-libbluray --enable-chromaprint --enable-gpl --enable-version3 --enable-openssl --enable-vulkan --enable-libplacebo --extra-version=7.1.3 --prefix=/usr/local
	  libavutil      59. 39.100 / 59. 39.100
	  libavcodec     61. 19.101 / 61. 19.101
	  libavformat    61.  7.100 / 61.  7.100
	  libavdevice    61.  3.100 / 61.  3.100
	  libavfilter    10.  4.100 / 10.  4.100
	  libswscale      8.  3.100 /  8.  3.100
	  libswresample   5.  3.100 /  5.  3.100
	  libpostproc    58.  3.100 / 58.  3.100
	Input #0, lavfi, from 'color=c=black:s=16x16:d=1':
	  Duration: N/A, start: 0.000000, bitrate: N/A
	  Stream #0:0: Video: wrapped_avframe, yuv420p, 16x16 [SAR 1:1 DAR 1:1], 25 fps, 25 tbr, 25 tbn
	Stream mapping:
	  Stream #0:0 -> #0:0 (wrapped_avframe (native) -> wrapped_avframe (native))
	Press [q] to stop, [?] for help
	Output #0, null, to 'pipe:':
	  Metadata:
	    encoder         : Lavf61.7.100
	  Stream #0:0: Video: wrapped_avframe, yuv420p(progressive), 16x16 [SAR 1:1 DAR 1:1], q=2-31, 200 kb/s, 25 fps, 25 tbn
	      Metadata:
	        encoder         : Lavc61.19.101 wrapped_avframe
	[out#0/null @ 0x562985f970c0] video:11KiB audio:0KiB subtitle:0KiB other streams:0KiB global headers:0KiB muxing overhead: unknown
	frame=   25 fps= 22 q=-0.0 Lsize=N/A time=00:00:01.00 bitrate=N/A speed=0.887x    
	May 23 17:19:32 INF finished rffmpeg successfully
	
2026-05-23 17:19:32.433 Info Strm Assistant: Custom ffmpeg supports bluray input protocol: True
2026-05-23 17:19:32.433 Info Strm Assistant: Custom ffmpeg supports smb input protocol: True
2026-05-23 17:19:32.433 Info Strm Assistant: Custom ffmpeg supports chromaprint: True
2026-05-23 17:19:32.433 Info Strm Assistant: Custom ffmpeg supports vulkan+libplacebo: True
2026-05-23 17:19:32.433 Info Strm Assistant: Custom ffmpeg uses rffmpeg backend: True
```

</details>

#### 插件设置

媒体信息提取的设置页中选择以上步骤创建的ffprobe软链接，保存后会有如下日志`rffmpeg backend: True`，ffmpeg设置类似。

![image](https://github.com/user-attachments/assets/bf71a655-f0a1-4bb7-8997-47e90338af38)
