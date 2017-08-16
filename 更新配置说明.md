## 更新配置说明

#### 更新配置的两种方式

UpdatePlugin的配置有两种配置方式。即分别通过UpdateConfig或者UpdateBuilder进行配置。

所有的可配置项均可在UpdateConfig或UpdateBuilder中进行配置：

1. UpdateConfig用于批量的对某一系列的更新提供基础配置。当使用UpdateConfig.getConfig()进行基础配置时。代表使用此时使用默认的配置。对于可能有多种地方需要使用的更新功能时。可通过UpdateConfig.createConfig()针对每个特殊的更新方式配置不同的基础配置：如普通app更新、网络下载插件更新、热修复更新等。

2. UpdateBuilder为真正发起更新请求的入口类。当使用UpdateBuilder.create()传递空参数时。表示使用的基础配置为UpdateConfig.getConfig()。即使用默认配置。而若需要使用特殊的基础配置时。则需要将UpdateConfig.createConfig()创建的新的基础配置类实例。通过create()方法传入进行使用。

#### 更新流程及配置

下方列出了从启动更新到更新完成的整套流程：

- [配置更新接口api](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9A%E6%9B%B4%E6%96%B0%E6%8E%A5%E5%8F%A3api)
- 启动访问更新api网络任务：[配置：检查更新接口网络任务](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9A%E6%A3%80%E6%9F%A5%E6%9B%B4%E6%96%B0%E6%8E%A5%E5%8F%A3%E7%BD%91%E7%BB%9C%E4%BB%BB%E5%8A%A1)
- 更新api返回数据解析。获取更新实体类:[配置：更新接口解析器
](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9A%E6%9B%B4%E6%96%B0%E6%8E%A5%E5%8F%A3%E8%A7%A3%E6%9E%90%E5%99%A8)
- 根据解析结果判断是否需要更新：[配置：更新检查器](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9A%E6%9B%B4%E6%96%B0%E6%A3%80%E6%9F%A5%E5%99%A8)
- 当需要更新时，根据[更新策略](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9A%E6%9B%B4%E6%96%B0%E7%AD%96%E7%95%A5)判断是否需要[展示有新更新时的通知](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9A%E6%A3%80%E6%9F%A5%E5%88%B0%E6%9C%89%E6%9B%B4%E6%96%B0%E6%97%B6%E7%9A%84%E9%80%9A%E7%9F%A5)
- 启动下载任务前，获取[下载APK缓存文件路径](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9Aapk%E7%BC%93%E5%AD%98%E6%96%87%E4%BB%B6%E8%B7%AF%E5%BE%84)，并对此文件进行[预检查](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9A%E5%AE%89%E8%A3%85%E5%8C%85%E6%A3%80%E6%9F%A5%E6%8E%A5%E5%8F%A3),判断是否是完好、有效的安装包。如果是。则跳过下载任务。
- 启动下载任务：[配置：APK下载网络任务](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9AAPK%E4%B8%8B%E8%BD%BD%E7%BD%91%E7%BB%9C%E4%BB%BB%E5%8A%A1)
- 启动下载任务同时根据[更新策略](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9A%E6%9B%B4%E6%96%B0%E7%AD%96%E7%95%A5)判断是否需要展示[下载进度通知](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9AAPK%E4%B8%8B%E8%BD%BD%E8%BF%9B%E5%BA%A6%E9%80%9A%E7%9F%A5)
- 下载完成，根据[更新策略](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9A%E6%9B%B4%E6%96%B0%E7%AD%96%E7%95%A5)判断是否需要展示[下载完成后的通知提醒](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9A%E4%B8%8B%E8%BD%BD%E5%AE%8C%E6%88%90%E5%AE%89%E8%A3%85%E5%89%8D%E9%80%9A%E7%9F%A5)。
- 确认安装。[进行apk安全检查](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9A%E5%AE%89%E8%A3%85%E5%8C%85%E6%A3%80%E6%9F%A5%E6%8E%A5%E5%8F%A3),检查通过再启动[安装器](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9Aapk%E5%AE%89%E8%A3%85%E5%99%A8)进行真正的安装操作。

于此同时。框架还提供两个更新回调接口:[更新api检查回调](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9A%E6%A3%80%E6%9F%A5%E6%9B%B4%E6%96%B0%E6%8E%A5%E5%8F%A3%E5%9B%9E%E8%B0%83%E9%80%9A%E7%9F%A5)与[下载任务回调通知](https://github.com/yjfnypeu/UpdatePlugin/wiki/%E9%85%8D%E7%BD%AE%EF%BC%9AAPK%E4%B8%8B%E8%BD%BD%E5%9B%9E%E8%B0%83%E7%9B%91%E5%90%AC)，用户可在对应的回调方法中做对应的适配操作。如日志打印、埋点追踪、后台更新任务定时重启操作等。

**以上各种配置。除(更新接口api)以及(更新接口解析器)必须由用户提供外，其余的配置均含有默认实现，可根据需要进行替换配置**











