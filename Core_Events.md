**Events**
> gsf 框架的通信对象，所有Module之间的交互无论是本地还是远程都使用以下接口实现。

***

## 事件流
<img src="https://github.com/pojol/utils/blob/master/Tmp/gsf_event_uml.png" width = "60%" />

***

## listen
> 用于侦听其他模块发送的消息

|-|-|
|:----|:----|
|module_id|需要侦听的模块ID
|event_id|需要侦听的事件ID
|function|消息的处理函数，返回值Args可以为空
		
```c++
 // c++
 listen(module_id, event_id, [&](gsf::ArgsPtr args, gsf::CallbackFunc callback = null) {		
     auto _xx = args.pop_xx();		
     ...

     //callback(...)
 });		
```
```lua
 -- lua	
 listen(module_id, event_id, function(args, callback) 		
     _xx = args[1]

     -- callback(...)
 end)
```

## dispatch
> 向某个模块发出一个事件

|-|-|
|:----|:----|
|target_module_id|目标模块ID
|event_id|派发出的事件ID
|args|事件的参数

```c++
// c++
dispatch(target_module_id, event_id, gsf::make_args(...), [&](gsf::ArgsPtr args) {
    res->pop_xxx();
})		

//...		
```		
```lua
-- lua
dispatch(target_module_id, event_id, evpack:xxx( ... ), function(args)
    res = args[1]
end)
```

## rpc
> 跨进程事件,在App::Config 中可以配置rpc消息的超时时间.

|-|-|
|:----|:----|
|rpc_event|远程事件ID，他们他们需要被定义在event::distributed的区间中
|module_id|自身的模块ID
|args|事件的参数
|callback|事件的回掉函数可以为空，如果不为空则必然会返回，succ代表成功，process如果不为-1则代表有多次返回，args为返回的参数

```c++		
// c++
rpc(rpc_event, module_id, gsf::make_args(values ... ), [&](const gsf::ArgsPtr &args, int32_t process, bool succ) {	
    if (succ) {
    	auto _ret = args->pop_xxx();
        ...
    }		
    else {
        printf(args->pop_err())
    }		
});
```
```lua
-- lua
rpc(rpc_event, module_id, evpack:xxx( ... ), function(res, progress, succ)
    if succ == true then		
	dump(res)	-- 展示下结构
    else
	logWarn("module_name", res[1])
    end
end)		
```