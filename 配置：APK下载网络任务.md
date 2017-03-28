### 作用

在检查到有更新时。下载最新的apk文件。并通知下载进度。

### 配置
```
[UpdateConfig.getConfig() / UpdateBuilder.create()]
    .downloadWorker(downloadWorker)
```

### 接口
[DownloadWorker](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/business/DownloadWorker.java)

### 默认实现
[DefaultDownloadWorker](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/business/DefaultDownloadWorker.java)

### 定制
```java
public class Worker extends DownloadWorker {

  @Override
  protected void download (String url, File target) throw Exception {
    // 参数url：下载的apk路径
    // 参数target: 需要将数据下载到的文件。由ApkFileCreator接口创建
    // 在此进行下载任务。可在此使用别的网络框架进行下载通知。(需注意只能使用同步请求)
    // 在下载过程当中。可通过super.sendUpdateProgress(offset, contentLength)进行进度通知
  }
}
```
