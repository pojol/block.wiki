> coordinate
>
> node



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

