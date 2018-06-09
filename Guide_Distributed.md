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

> 主要职责

1. 管理和root之间的链接
2. 管理rpc消息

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

