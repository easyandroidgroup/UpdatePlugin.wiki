### 作用
指定APK下载路径与下载的APK命名

### 配置
```
[UpdateConfig.getConfig() / UpdateBuilder.create()]
   .fileCreator(fileCreator)
```

### 接口
[ApkFileCreator](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/creator/ApkFileCreator.java)

### 默认实现
[DefaultFileCreator](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/creator/DefaultFileCreator.java)

### 定制
```
public class FileCreator implements ApkFileCreator {
    @Override
    public File create(String versionName) {
        // 在此提供一个File用于在下载apk时进行数据写入。
        // 对于高版本使用时。若不是使用的默认缓存路径。则需要先运行时请求相关权限。请注意
        return appFile;
    }
}
```