---
<table>
    <tr>
        <td colspan="3"><b>core</b></td>
    </tr>
    <tr>
        <td>listen</td>
        <td>dispatch</td>
        <td>boardcast</td>
    </tr>
</table>
<table>
    <tr>
        <td colspan="3"><b>interface</b></td>
    </tr>
    <tr>
        <td><a href="https://github.com/pojol/block/wiki/Events#getModule">getModule</a></td>
        <td><a href="https://github.com/pojol/block/wiki/Events#getName">getName</a></td>
        <td><a href="https://github.com/pojol/block/wiki/Events#getMachine">getMachine</a></td>
    </tr>
    <tr>
        <td><a href="https://github.com/pojol/block/wiki/Events#getUUID">getUUID</a></td>
        <td><a href="https://github.com/pojol/block/wiki/Events#getSystemTick">getSystemTick</a></td>
        <td><a href="https://github.com/pojol/block/wiki/Events#createModule">createModule</a></td>
    </tr>
    <tr>
        <td><a href="https://github.com/pojol/block/wiki/Events#createDynamicModule">createDynamicModule</a></td>
        <td><a href="https://github.com/pojol/block/wiki/Events#deleteModule">deleteModule</a></td>
        <td><a href="https://github.com/pojol/block/wiki/Events#initCfg">initCfg</a></td>
    </tr>
        <tr>
        <td><a href="https://github.com/pojol/block/wiki/Events#run">run</a></td>
        <td><a href="https://github.com/pojol/block/wiki/Events#exit">exit</a></td>
        <td></td>
    </tr>
</table>
<table>
    <tr>
        <td colspan="3"><b>utils</b></td>
    </tr>
    <tr>
        <td><a href="https://github.com/pojol/block/wiki/Events#Logger">Logger</a></td>
        <td><a href="https://github.com/pojol/block/wiki/Events#Timer">Timer</a></td>
    </tr>
</table>
<table>
    <tr>
        <td colspan="3"><b>event</b></td>
    </tr>
    <tr>
        <td>base::module_init_succ</td>
        <td>base::module_shut_succ</td>
        <td>lua::reload</td>
    </tr>
    <tr>
        <td>network::<a href="https://github.com/pojol/block/wiki/Events#tcp_make_connector">tcp_make_connector</a></td>
        <td>network::<a href="https://github.com/pojol/block/wiki/Events#tcp_make_acceptor">tcp_make_acceptor</a></td>
        <td>network::<a href="https://github.com/pojol/block/wiki/Events#tcp_new_connect">tcp_new_connect</a></td>
    </tr>
    <tr>
        <td><a href="https://github.com/pojol/block/wiki/Events#tcp_kick_connect">tcp_kick_connect</a></td>
        <td><a href="https://github.com/pojol/block/wiki/Events#tcp_dis_connect">tcp_dis_connect</a></td>
        <td><a href="https://github.com/pojol/block/wiki/Events#tcp_send">tcp_send</a></td>
    </tr>
    <tr>
        <td><a href="https://github.com/pojol/block/wiki/Events#tcp_recv">tcp_recv</a></td>
        <td>db::connect</td>
        <td>db::execSql</td>
    </tr>
    <tr>
        <td>db::update</td>
        <td>db::load</td>
        <td>db::insert</td>
    </tr>
    <tr>
	<td>node::create</td>
	<td>node::regist</td>
	<td>coordinat::regist</td>
    </tr>
    <tr>
	<td>coordinat::unregist</td>
	<td>coordinat::adjust_weight</td>
	<td>coordinat::select</td>
    </tr>
</table>
---

> 表格中列出了block框架中所有的接口和事件
>
> core 标记代表系统中最核心的接口
>
> interface 标记代表系统所提供的可以直接访问的接口（一般由APP. 获取
>
> utils 标记和interface类似，它代表了系统周边的一些接口
>
> event 标记代表了系统中各个Module所提供的事件接口



### app

> 基础型接口, 定义位于application.h

#### getName

> 获取App的名称  v0.0.1  ✔

```c++
//c++
auto _appName = APP.getName()
--lua
_appName = APP:getName()
```



#### getModule

> 通过moduleName获取对应Module的ID，仅支持静态创建的Module   v0.0.1  ✔

```c++
//c++
auto _moduleID = APP.getModule("")
--lua
_moduleID = APP:getModule("")
```



#### getMachine

> 获得机器ID，在AppConfig中设置。   v0.0.1  ✔ 

```c++
//c++
auto _machineID = APP.getMachine()
--lua
_machineID = APP:getMachine()
```



#### getUUID

> 获得唯一ID（保证集群内唯一   v0.0.1  ✔ 

```c++
//c++
auto _uuid = APP.getUUID()
--lua
_uuid = APP:getUUID()
```



#### getSystemTick

> 获得当前的系统毫秒数   v0.0.1  ✔ 

```c++
//c++
auto _tick = APP.getSystemTick()
--lua
_tick = APP:getSystemTick()
```



#### initCfg

> 通过配置初始化App  v0.0.1  ✔

```c++
//c++ only
block::AppConfig cfg;
cfg.xx = xx;
APP.initCfg(cfg)
```



#### createModule

> 创建一个静态模块  v0.0.1  ✔

```c++
//c++ only
App.createModule(new block::xxxModule)
```



#### createDynamicModule

> 动态创建一个模块  v0.0.1  ✔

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



#### deleteModule

> 通过ModuleID删除一个注册在App内的Module  v0.0.1  ✔

```c++
//c++
APP.deleteModule()
--lua
APP:deleteModule()
```



#### run

> 驱动进程进入帧循环  v0.0.1  ✔

```c++
//c++ only
App.run()
```



#### exit

> 驱动进程进入退出逻辑  v0.0.1  ✔

```c++
//c++
APP.exit()
--lua
APP:exit()
```



***

#### Timer

> utils::timer

```c++
//c++
// block::utils::delay_ 中有多个延时策略可以选择
auto _tid = TIMER.delay(block::utils::delay_milliseconds(milliseconds), [=](){
   // arrived 
});

// 移除某个未触发的timer
TIMER.remove(_tid)

--lua
_tid = self:delay(milliseconds, function()
	-- arrived
end)
```



#### Logger

> utils::logger

```c++
//c++
// c++层的日志的序列化基于libfmt
INFO_LOG("")
INFO_FMTLOG("{}", arg)
    
--lua
-- lua层的日志自行拼接，执行的时候会调用c++层的 INFO_LOG
self:logInfo("" .. "")
```



***



### module

> 服务型接口, 定义位于event_list.h 和 event_list.lua

#### tcp_make_acceptor

> 创建一个TCP接收器   v0.0.1  ✔

```lua
--lua
dispatch(acceptor_m_, eid.network.tcp_make_acceptor, "127.0.0.1", 8001)
```



#### tcp_make_connector

> 创建一个TCP连接器    v0.0.1  ✔

```lua
--lua
dispatch(conn_m_, eid.network.tcp_make_connector, "127.0.0.1", 8001)
```



####tcp_new_connect

> 接收到一个新的连接（适用于 acceptor   v0.0.1  ✔

```lua
--lua
listen(eid.network.new_connect, function(args)
	_fd = args[1]
end)
```



#### tcp_dis_connect 

> 连接被断开, 只有连接错误才会收到这条事件（服务器主动kick不会   v0.0.1  ✔

```lua
--lua
listen(eid.network.dis_connect, function(args)
	_fd = args[1]
end)
```



#### tcp_kick_connect 

> 踢掉某个现有的连接  v0.0.1  ✔

```lua
--lua
dispatch(acceptor_m_, eid.network.kick_connect, fd)
```