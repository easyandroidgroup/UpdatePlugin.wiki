### 作用
使用下载的apk文件。执行启动安装操作。可在此对不同的安装行为进行定制

### 配置
```
[UpdateConfig.getConfig()/UpdateBuilder.create()]
    .installStrategy(installStrategy)
```

### 接口
[InstallStrategy](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/strategy/InstallStrategy.java)

### 默认实现
[DefaultInstallStrategy](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/strategy/DefaultInstallStrategy.java)

### 定制
```java
public class CustomInstallStrategy implements InstallStrategy{

    @Override
    public void install(Context context, String filename, Update update) {
        // 对apk文件filename执行安装操作
    }
}
```
