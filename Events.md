[app](#app) <br />
<br />
[network](#network) <br />
[timer](#timer) <br />

## app
> app 接口比较特殊，在gsf中只有app提供的接口是可以直接调用的，c++／lua 都可以APP.xxx调用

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