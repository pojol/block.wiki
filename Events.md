> block 提供的接口一共有两类，app提供基础型的接口，module提供服务型的接口。 当然用户也可以添加修改自己的服务，为自己的服务定义接口等.

### app

> 基础型接口, 定义位于application.h

<table><tr><td>getName</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">获取App的名</td></tr></table>

```c++
//c++
auto _appName = APP.getName()
--lua
_appName = APP:getName()
```

<table><tr><td>getModule</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">通过moduleName获取对应Module的ID，仅支持静态创建的Module</td></tr></table>

```c++
//c++
auto _moduleID = APP.getModule("")
--lua
_moduleID = APP:getModule("")
```

<table><tr><td>getMachine</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">获得机器ID，在AppConfig中设置。</td></tr></table>

```c++
//c++
auto _machineID = APP.getMachine()
--lua
_machineID = APP:getMachine()
```

<table><tr><td>getUUID</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">获得唯一ID（保证集群内唯一</td></tr></table>

```c++
//c++
auto _uuid = APP.getUUID()
--lua
_uuid = APP:getUUID()
```

<table><tr><td>getSystemTick</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">获得当前的系统毫秒数</td></tr></table>

```c++
//c++
auto _tick = APP.getSystemTick()
--lua
_tick = APP:getSystemTick()
```

<table><tr><td>initCfg</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">通过配置初始化App</td></tr></table>

```c++
//c++ only
block::AppConfig cfg;
cfg.xx = xx;
APP.initCfg(cfg)
```

<table><tr><td>createModule</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">创建一个静态模块</td></tr></table>

```c++
//c++ only
App.createModule(new block::xxxModule)
```

<table><tr><td>createDynamicModule</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">动态创建一个模块</td></tr></table>

```c++
//动态创建的Module 需要在c++层预定义
namespace block{
    namespace modules{
        REGISTER_CLASS(XXModule)
    }
}

//c++
auto _moduleID = App.createDynamicModule("XXModule")
--lua
_moduleID = App:createDynamicModule("XXModule")

//! 注 如非必要尽量不要使用dynamic module， 在使用dynamic module前最好理解好module的状态变化管理
```

<table><tr><td>deleteModule</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">通过ModuleID删除一个注册在App内的Module</td></tr></table>

```c++
//c++
APP.deleteModule()
--lua
APP:deleteModule()
```

<table><tr><td>run</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">驱动进程进入帧循环</td></tr></table>

```c++
//c++ only
App.run()
```

<table><tr><td>exit</td> <td>v0.0.1</td><td>✖</td></tr><tr><td colspan="3">驱动进程进入退出逻辑</td></tr></table>

```c++
//c++
APP.exit()
--lua
APP:exit()
```



### module

> 服务型接口, 定义位于event_list.h 和 event_list.lua



[app](#app)  

> app接口比较特殊，在gsf中只有app提供的接口是可以直接调用的，c++／lua 都可以APP.xxx调用
<br/>

[network](#network) 
> 网络模块， 基于libevent实现目前只支持TCP协议

[distributed](#distributed) 
> 分布式相关模块主要包含Node（进程之间访问的代理，Coordinator（负载均衡， election（选主,暂未实现

[timer](#timer) 
> 时钟模块

[lua](#luaproxy)
> lua 代理模块 支持创建，销毁，重载 Lua虚拟机 （每一个虚拟机 = 一个gsf::module

[log](#logger)
> 日志模块

[dbProxy](#mysqlproxy)
> data base代理模块, 封装mysql相关操作，如果启用redis则会对数据进行cache，并自动灾备，恢复。

## app
|接口名|注释|参数列表|返回值|状态
|:----|:----|:----|:----|:----
|get_app_name|获得进程的名称|nil|string|✔
|get_module|通过名字获取某个Module的实例ID， 仅支持静态创建的Module| module_name | module_id | ✔
|get_machine|获取进程的机器ID|nil|machine_id|✔
|get_uuid|获得在集群内产生的唯一ID （需要通过cfg.machine_id 来保证不同实例之间的区别| nil | uuid |✔
|init_cfg|初始化进程| cfg | nil | ✔
|create_module|创建一个Module|module_name|nil|✔
|create_dynamic_module|创建一个动态Module （动态创建的Module同样能保证它的state被分配在不同的帧上| module_type| module_id|✔
|delete_module| 删除一个Module| module_id| succ | ✔
|run | 进程的主循环| nil | nil |✔
|exit| 进程的退出逻辑 | nil | nil | ✖

## network
|事件名|注释|参数列表|事件类型|返回值|状态
|:----|:----|:----|:----|:----|:----
|make_connector| 创建一个连接器|module_id<br/> ip<br/> port| dispatch| succ<br/> reason | ✔
|send| 发送一条网络消息(如果是connector则不需要传入fd | fd<br/> msg_id<br/> msg_block | dispatch | nil | ✔
|recv| 接收到一条网络消息| fd<br/> msg_id<br/> msg_block| listen | nil | ✔
|new_connect| 连接建立成功| fd | listen | nil | ✔
|dis_connect| 连接被断开 | fd | listen | fd<br/> reason | ✔
|kick_connect| 从接收端踢掉某个连接 | fd | dispatch | succ<br/> reason | ✔

## distributed
|事件名|注释|参数列表|事件类型|返回值|状态|
|:----|:----|:----|:----|:----|:----
|coordinat_regist|将Node（封装跨进程相关服务的类）绑定到Coordinator| node_type<br/> node_id<br/> root_ip<br/> root_port<br/> [{module_name, module_id, module_fautre} ..] | rpc | args <br/> progress<br/> succ | ✔
|coordinat_unregit| 解除Node 和 Coordinator之间的绑定 | node_id | rpc | args<br/> progress<br/> succ | ✔
|coordinat_adjust_weight | 调整Node在Coordinator中的权重 | node_id<br/> module_name<br/> module_fature<br/> weight| rpc | args<br/> progress<br/> succ | ✔
|coordinat_select | 在集群中通过module_name挑选一个相对较轻的Node （也可以通过fature指定Node | module_name<br/> modeule_fautre |rpc | args<br/> progress<br/> succ | ✔


## timer
|事件名|注释|参数列表|事件类型|返回值|状态|
|:----|:----|:----|:----|:----|:----|
|delay_milliseconds| 延时若干秒触发| tag<br/> milliseconds| dispatch| nil| ✔ |
|delay_day| 延时一天触发|tag<br/> hour<br/> minute| dispatch | nil| ✔
|delay_month| 延时一月触发|tag<br/> day<br/> hour<br/> minute| dispatch| nil| ✖
|remove_timer| 从Timer列表中移除某个Timer| tag | dispatch | nil | ✔
|timer_arrive| 触发Timer | nil | listen | tag |✔

## luaProxy
|事件名|注释|参数列表|事件类型|返回值|状态|
|:----|:----|:----|:----|:----|:----
|create| 创建一个lua module|module_id<br/> script_name<br/>| dispatch | succ | ✔ 
|reload| 重载一个lua module，重载会先走退出流程保留module_id后在重新创建一个新的lua module| module_id | dispatch | succ | ✔ 
|destory| 销毁一个lua module| module_id | dispatch| succ | ✔ 

## mysqlProxy
|事件名|注释|参数列表|事件类型|返回值|状态|
|:----|:----|:----|:----|:----|:----
|connect| 连接到mysql | host<br/> user<br/> password<br/> dbName <br/> port<br/> useCahe<br/> | dispatch | succ | ✔ 
|callback| mysql相关查询的返回 | nil | listen | execID <br/> succ <br/> progress <br/> resBody <br/> | ✔ 
|execSql | 执行一条sql语句 | module_id<br/> sql | dispatch | args<br/> progress<br/> succ | ✔
|load| 加载表数据 | field<br/> id<br/> | dispatch | execID | ✔
|insert| 插入行 | field<br/> table_id<br/> [{key,value} .. ] | dispatch | execID | ✔
|update| 更新表 | field<br/> table_id<br/> [{key,value} .. ] | dispatch | execID | ✔

## logger
|事件名|注释|参数列表|事件类型|返回值|状态|
|:----|:----|:----|:----|:----|:----
|print|输出日志|loglv<br/> log<br/>| dispatch| nil | ✔ 
|nodebug|关闭/打开调试日志| flag | dispatch| nil|✔ 