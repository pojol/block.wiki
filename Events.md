## app
> app 接口比较特殊，在gsf中只有app提供的接口是可以直接调用的，c++／lua 都可以APP.xxx调用

## network
|事件名|注释|参数列表|事件类型|返回值|状态
|:----|:----|:----|:----|:----|:----
|make_connector| 创建一个连接器|module_id, ip, port| dispatch| succ, reason | ✔
|send| 发送一条网络消息(如果是connector则不需要传入fd | fd, msg_id, msg_block | dispatch | nil | ✔
|recv| 接收到一条网络消息| fd, msg_id, msg_block| listen | nil | ✔
|new_connect| 连接建立成功| fd | listen | nil | ✔
|dis_connect| 连接被断开 | fd | listen | fd, reason | ✔
|kick_connect| 从接收端踢掉某个连接 | fd | dispatch | succ, reason | ✖


## timer
|事件名|注释|参数列表|事件类型|返回值|状态|
|:----|:----|:----|:----|:----|:----
|delay_milliseconds| 延时若干秒触发| module_id, milliseconds| dispatch| timer_id | ✔ |
|delay_day| 延时一天触发|module_id, hour, minute| dispatch | timer_id | ✖
|delay_month| 延时一月触发|module_id, day, hour, minute| dispatch| timer_id | ✖
|remove_timer| 从Timer列表中移除某个Timer| timer_id | dispatch | succ | ✔
|timer_arrive| 触发Timer | nil | listen | timer_id|✔