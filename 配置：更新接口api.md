### 作用
配置用于给更新接口网络任务提供接口api的地址。

### 配置
```
[UpdateConfig.getConfig()/UpdateBuilder.create()]
    // url与checkEntity二选一进行配置。
    .url(url)// 此方法代表使用GET请求
    .checkEntity(entity)// 或者传递api实体对象。默认支持url/method/params。
```

### 接口
[InstallStrategy](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/strategy/InstallStrategy.java)

### 默认实现
[CheckEntity](https://github.com/yjfnypeu/UpdatePlugin/blob/master/updatepluginlib/src/main/java/org/lzh/framework/updatepluginlib/model/CheckEntity.java)

### 定制
可根据需要继承CheckEntity。并提供更多数据。需要注意的是。如果有新提供的数据。请记得需要同时定制对应的网络任务。以接入新数据做网络请求
