### 作用
对UpdateParser所解析返回的更新数据实体类进行检查，判断是否需要更新

### 配置
```
[UpdateConfig.getConfig() / UpdateBuilder.create()]
    .setUpdateChecker(checker)
```

### 接口
[UpdateChecker](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/base/UpdateChecker.java)

### 默认实现
[DefaultUpdateChecker](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/impl/DefaultUpdateChecker.java)

### 定制
```java
public class DefaultChecker implements UpdateChecker {
    @Override
    public boolean check(Update update) {
        // 使用本地数据与update实体类数据进行比对。判断当前版本是否需要更新
        // 返回是否需要更新此版本。true为需要更新
        return checked;
    }
}
```