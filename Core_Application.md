**App**
> App是对进程的一个封装，提供了进程的配置选项还有管理Module的功能。

```c++
int main()
{
      gsf::Application app;
      gsf::AppConfig cfg;

      app.init_cfg(cfg);

      app.create_module( xxx );
      //...

      app.run();

      return 0;
}
```

***

## Interface 
|-|-|
|:----|:----|
|get_app_name| 获得进程的名称
|get_module|通过名字获取某个Module的实例ID， 仅支持静态创建的Module。
|get_machine|获取进程的机器ID
|get_uuid|获得在集群内产生的唯一ID （需要通过cfg.machine_id 来保证不同实例之间的区别
|init_cfg|初始化进程
|create_module| 创建一个Module
|create_dynamic_module| 创建一个动态Module （动态创建的Module同样能保证它的state被分配在不同的帧上
|delete_module|删除一个Module
|run| 进程的主循环
|exit| 进程的退出逻辑

***

## Frame
> 在App中帧是一个重要的概念， 它代表了主循环中的一次轮询。每个Module::State都会被分配到不同的帧上处理。在Cfg中可以配置帧的刷新频率
 