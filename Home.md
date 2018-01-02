欢迎使用UpdatePlugin自动更新框架

**加入依赖**

LastestVersion= [![](https://jitpack.io/v/yjfnypeu/UpdatePlugin.svg)](https://jitpack.io/#yjfnypeu/UpdatePlugin)

```groovy
compile "com.github.yjfnypeu:UpdatePlugin:$LastestVersion"
```

查看更新日志：[更新日志](https://github.com/yjfnypeu/UpdatePlugin/releases)

**初始化配置：**

对于app更新配置。建议可放置于Application中进行配置。

```java
// UpdateConfig为全局配置。当在其他页面中。使用UpdateBuilder进行检查更新时。
// 对于没传的参数，会默认使用UpdateConfig中的全局配置
UpdateConfig.getConfig()
            // url 与 checkEntity方法可任选一种填写，且至少必填一种。
            // 数据更新接口数据，此时默认为使用GET请求
            .setUrl(url)
            // 类似url方法。CheckEntity方法可填写url,params,method。可在此设置为使用post请求
            .setCheckEntity(checkEntity)
            // 必填：用于从数据更新接口获取的数据response中。解析出Update实例。以便框架内部处理
            .setUpdateParser(new UpdateParser() {
                @Override
                public Update parse(String response) {
                    // 此处根据上面url接口返回的数据response进行update类组装。框架内部会使用此
                    // 组装的update实例判断是否需要更新以做进一步工作
                    return update;
                }
            })
```

**启动后台更新**


```java
// time为重启间隔时间，即当检查失败或者当前无更新时。延迟time(毫秒)时间后进行更新任务重启。
UpdateBuilder.create().checkForDaemon(time);
```

**启动更新**

```java
// 可在任意线程进行调用
UpdateBuilder.create().check();
```

**首次使用的请先参考此处的[更新配置说明](https://github.com/yjfnypeu/UpdatePlugin/wiki/Configurations-Explains)**

***使用时若遇到问题。可以考虑通过关键字UpdatePluginLog进行日志过滤。辅助定位问题。***
