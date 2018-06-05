> block 提供的接口一共有两类，app提供基础型的接口，module提供服务型的接口。 当然用户也可以添加修改自己的服务，为自己的服务定义接口等.

|              |                     |                    |             |               |
| ------------ | ------------------- | ------------------ | ----------- | ------------- |
| getName      | getModule           | getMachine         | getUUID     | getSystemTick |
| createModule | createDynamicModule | deleteModule       | run         | exit          |
| Logger       | tcp_make_acceptor   | tcp_make_connector | new_connect | dis_connect   |
| kick_connect | Timer               | initCfg            |             |               |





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



***

<table><tr><td>Timer</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">Timer</td></tr></table>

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



<table><tr><td>Logger</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">Logger</td></tr></table>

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

<table><tr><td>tcp_make_acceptor</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">创建一个TCP接收器</td></tr></table>

```lua
--lua
dispatch(acceptor_m_, eid.network.tcp_make_acceptor, "127.0.0.1", 8001)
```



<table><tr><td>tcp_make_connector</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">创建一个TCP连接器</td></tr></table>

```lua
--lua
dispatch(conn_m_, eid.network.tcp_make_connector, "127.0.0.1", 8001)
```



<table><tr><td>new_connect</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">接收到一个新的连接（适用于 acceptor</td></tr></table>

```lua
--lua
listen(eid.network.new_connect, function(args)
	_fd = args[1]
end)
```



<table><tr><td>dis_connect </td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">连接被断开, 只有连接错误才会收到这条事件（服务器主动kick不会</td></tr></table>

```lua
--lua
listen(eid.network.dis_connect, function(args)
	_fd = args[1]
end)
```



<table><tr><td>kick_connect</td> <td>v0.0.1</td><td>✔</td></tr><tr><td colspan="3">踢掉某个现有的连接</td></tr></table>

```lua
--lua
dispatch(acceptor_m_, eid.network.kick_connect, fd)
```