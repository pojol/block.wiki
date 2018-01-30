**Network**
> gsf上目前的网络模块是基于libevent实现的，目前只支持TCP协议。

***

## Connector
> 表示一个Tcp的连接端

|事件名|注释|参数列表|事件类型|返回值|状态
|:----|:----|:----|:----|:----|:----
|make_connector| 创建一个连接器|module_id, ip, port| dispatch| succ, reason | ✔
|send| 发送一条网络消息| msg_id, msg_block | dispatch | nil | ✔
|recv| 接收到一条网络消息| fd, msg_id, msg_block| listen | nil | ✔
|new_connect| 连接建立成功| fd | listen | nil | ✔
|dis_connect| 连接被断开 | fd | listen | fd, reason | ✔

```c++
// 示例代码：用c++使用Connector （lua 和 c++ 都是差不多的形式， 完整代码在gsf::sample::echo

listen(this, eid::network::new_connect, [&](const gsf::ArgsPtr &args){
      auto _fd = args->pop_fd();

      // 连接成功就可以向接收器发送消息了，connector的send 是不需要携带fd参数的。
      dispatch(connector_m_, eid::network::send, gsf::make_args(msg_id, msg_body));

      return nullptr;
});

listen(this, eid::network::recv, [&](const gsf::ArgsPtr &args) {
      auto _fd = args->pop_fd();
      auto _msg_id = args->pop_msgid();
      auto _msg_body = args->pop_block();  //取完包头就可以取包体了， 这里的包体用户可以自定义消息格式。 如果需要将消息加密或压缩可以自定义包头格式
});

// 创建连接器， 这里需要注意的是如果make_connector事件 和new_connector等事件在同一个状态中的话，将make_connector写在尾部，因为在同一帧内事件是有序执行的。
dispatch(connector_m_, eid::network::make_connector, gsf::make_args(module_id, "ip", port));

```


## Acceptor
> 表示一个Tcp的接收端

|事件名|注释|参数列表|事件类型|返回值|状态
|:----|:----|:----|:----|:----|:----
|make_acceptor| 创建一个连接器| module_id, ip, port| dispatch | succ, reason| ✔
|send| 发送一条网络消息 | fd, msg_id, msg_block | dispatch | nil | ✔
|recv| 接收到一条网络消息| fd, msg_id, msg_block | listen | nil | ✔
|new_connect| 监听到有一个新的连接 | fd | listen | nil | ✔
|dis_connect| 某个连接断开 | fd | listen | fd, reason | ✔
|kick_connect| 从接收端踢掉某个连接 | fd | dispatch | succ, reason | ✖
``` lua
-- 示例代码：用lua使用Acceptor， 完整代码在gsf::sample::echo

listen(module_id, eid.network.new_connect, function(args)
      -- 在lua中所有的args的对象类型都为 table
      _fd = args[1]

      -- 接收器的send事件需要携带fd参数（这里和connector有区别
      dispatch(acceptor_m_, eid.network.send, evpack:send(fd, msg_id, msg_body)
end)

listen(module_id, eid.network.dis_connect, function(args)
      _fd = args[1]
end)

dispatch(acceptor_m_, eid.network.make_acceptor, evpack:make_acceptor(module_id, ip, port))
```
