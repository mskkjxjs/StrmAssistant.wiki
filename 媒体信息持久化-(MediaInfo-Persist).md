### 用途

重新建库或者媒体库路径变化后，只能重扫媒体信息，带来不必要的流量和时间浪费。媒体信息持久化可以在提取媒体信息的同时保存成`json`文件，存于媒体同目录，下次再扫媒体信息时，会优先尝试从`json`文件恢复。

![image](https://github.com/user-attachments/assets/d26ea158-0d50-4bda-9849-eff6636d2c88)

持久化的媒体信息存于`-mediainfo.json`为后缀的文件中，如图所示。媒体信息同时包含章节片头等信息，可一并恢复。

![image](https://github.com/user-attachments/assets/b17bc2a6-368b-4662-91aa-dc25365e9e84)

对于已扫出媒体信息的现有媒体，可运行以下计划任务完成持久化。

![image](https://github.com/user-attachments/assets/c529a4b7-50fb-4f7c-a66f-9a62ee21714f)

### 已知问题

持久化后，如果章节片头有更新，因无事件机制或修改时间，因此无法更新`json`，但可以删除后重新运行持久化计划任务。
