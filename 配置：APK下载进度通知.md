###作用
在APK下载时，显示下载进度条通知

###配置
```java
[UpdateConfig.getConfig() / UpdateBuilder.create()]
    .downloadDialogCreator(creator)
```

###接口
[DownloadCreator](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/creator/DownloadCreator.java)

###默认实现
[DefaultNeedDownloadCreator](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/creator/DefaultNeedDownloadCreator.java)

###定制
```java
public class DefaultNeedDownloadCreator implements DownloadCreator {
    @Override
    public UpdateDownloadCB create(Update update,Activity activity) {
        // 当更新策略中的UpdateStrategy.isShowDownloadDialog为true时。在下载前会调用到此进行进度条通知容器创建。
        // update: 更新数据实体类
        // activity: 当前顶层的Activity实例。
        // 在此创建一个UpdateDownloadCB实例。下载时的进度会通知到此实例回调中来。然后即可对界面进行更新做进度显示操作。
    }
}
```
