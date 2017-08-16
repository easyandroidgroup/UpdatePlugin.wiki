### 作用
指定下载的apk缓存文件路径。需注意若配置的路径为非应用的私有缓存目录。高版本上需要先进行权限请求

### 配置
```
[UpdateConfig.getConfig()/UpdateBuilder.create()]
    .fileCreator(fileCreator)
```

### 接口
[ApkFileCreator](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/creator/ApkFileCreator.java)

### 默认实现
[DefaultFileCreator](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/creator/DefaultFileCreator.java)

### 定制
*此实现类主要用于给用户做轻提示通知。此处的通知不会影响到更新流程*
```java
public class CustomFileCreator implements ApkFileCreator {
    @Override
    public File create(String versionName) {
        // 创建可用的APK缓存文件路径。
    }
}
```
