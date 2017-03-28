### 作用
在进行APK下载的时候。获取下载进度进行显示。主要用于显示下载进度条

### 配置
```
[UpdateConfig.getConfig()/UpdateBuilder.create()]
    .downloadCB(callback)
```

### 接口
[UpdateDownloadCB](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/callback/UpdateDownloadCB.java)

### 默认实现
无

### 定制
*此实现类主要用于给用户做轻提示通知。此处的通知不会影响到更新流程*
```java
public class CallBack implements UpdateDownloadCB {
    @Override
    public void onUpdateStart() {
        // 下载更新包开始
    }

    @Override
    public void onUpdateComplete(File file) {
        // 下载更新包完成
    }

    @Override
    public void onUpdateProgress(long current, long total) {
        // 下载更新包进度通知
    }

    @Override
    public void onUpdateError(int code, String errorMsg) {
        // 下载更新包出错
    }
}
```
