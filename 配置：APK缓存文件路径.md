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

```java
public class CustomFileCreator implements ApkFileCreator {
    @Override
    public File create(String versionName) {
        // 创建可用的APK缓存文件路径。请注意：在指定的文件路径在非私有目录下时，注意先手动获取运行时权限
    }
}
```
