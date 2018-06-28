> sequence diagram 部分的图像需要用标准markdown解析

`regist sequence` 

```sequence
nodeA->root: ①建立连接
nodeA->root: ②将向分布式网络开放的Module注册进Coordinat
root->nodeA: ③将Coordinat信息回复给A
nodeB->root: ①建立连接
nodeB->root: ②将向分布式网络开放的Module注册进Coordinat
root->nodeB: ③将Coordinat信息回复给B
root->nodeA: ④将Coordinat信息进行广播（广播给A
nodeA->nodeB: ①建立连接
nodeC->root: ①建立连接
nodeC->root: ②将向分布式网络开放的Module注册进Coordinat
root->nodeC: ③将Coordinat信息回复给C
root->nodeA: ④将Coordinat信息进行广播（广播给A
nodeA->nodeC: ①建立连接
root->nodeB: ④将Coordinat信息进行广播（广播给B
nodeB->nodeC: ①建立连接
```

`rpc sequence`

``` sequence
moduleA->nodeA: rpc(moduleName, args, callback)
Note right of nodeA: 查询是否有module信息（假设有
nodeA->nodeB: 将rpc消息发送到 权重值最大的Node B
nodeB->moduleB: 将消息转交给本地的module mailbox
```



#### node

> node module 主要用于管理 和 root节点的连接关系， 维护本地的coordinate 信息，以及rpc 调用信息。

```lua
--config
{
    node_id,
    node_type,
    node_ip,
    node_port,
    
    -- 必须拥有一个root服务器
    root_ip,
    root_port,
    
    -- app 中需要被注册进root的module列表 (服务列表
    { {"moduleName", moduleID}, }
}
```

#### coordinate

> 在集群中需要一个coordinate服务保存所有的node信息，并对所有服务进行变化广播。 因为是所有节点的中枢所以这个服务不太推荐添加其他业务逻辑以保证最低可能的宕机风险。



#### 使用

```lua
-- setp 1:
node_cfg = {
    -- ...
}
dispatch(node_m_, event.node_init, node_cfg)
```

```lua
-- setp 2:
listen(event.module_init_succ, function(args)
	-- node init success!
    
     -- 如果callback == nil 则不返回任何信息
     -- res = {
     	-- code : 错误码, 成功 | 超时错误 | 逻辑业务错误
     	-- info : {}
     --}
     rpc("moduleName", event.xxx, args, function(args)
     	
     end)
end)
```



1. 如何进行远程调用（rpc
   1. 管理连接状态
   2. 通知异常状态
2. 服务不可用时的恢复流程
   1. 不做高可用，保存故障现场
   2. 数据要进行灾备处理
   3. 处理业务的时候要考虑到服务不可用

```c++
dispatch(event::rpc, args)
listen(event::rpc_callback, func(args, count succ, msg) 
    if !succ {
        warning(msg)
        // todo
    }
end)

```

