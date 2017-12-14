### 作用
提供一个安装策略。便于针对不同的应用场景。定制不同的安装策略实现。

### 配置
```
[UpdateConfig.getConfig()/UpdateBuilder.create()]
    .setInstallStrategy(installStrategy)
```

### 接口
[InstallStrategy](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/base/InstallStrategy.java)

### 默认实现
[DefaultInstallStrategy](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/impl/DefaultInstallStrategy.java)

### 定制
```java
public class CustomInstallStrategy implements InstallStrategy{

    @Override
    public void install(Context context, String filename, Update update) {
        // 对apk文件filename执行安装操作
    }
}
```
