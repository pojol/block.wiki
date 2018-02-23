## client
> 客户端所有的逻辑

1. 获取需要用到的功能模块ID （需初始化时注册进APP
2. 监听网络相关的消息
3. 创建连接器

> 完整代码位于 script/echo/client.lua

***

```lua
module = {
    before_init = function(dir) end,
    init = function() end,
    execute = function() end,
    shut = function() end,
}

conn_m_ = 0
log_m_ = 0

module.before_init = function(dir)

    local package_path = {}
    table.insert(package_path, dir .. "/common/?.lua")
    package.path = table.concat(package_path, ';')

    require "utils"

    log_m_ = APP:get_module("LogModule")
    logInfo("client", "log : " .. log_m_)

    conn_m_ = APP:get_module("ConnectorModule")
    logInfo("client", "connector module : " .. conn_m_)

    logInfo("client", "module id : " .. module_id)
end

module.init = function()
    -- 监听连接成功
    listen(module_id, eid.network.new_connect, function(args)
        logInfo("client", "new connect fd : " .. args[1])

        dispatch(conn_m_, eid.network.send, evpack:send2(1001, "hello"))
    end)

    -- 接收到消息
    listen(module_id, eid.network.recv, function(args)
        _fd = args[1]
	_msgid = args[2]

        logInfo("client", "recv : " .. args[3])

        --dispatch(conn_m_, eid.network.send, evpack:send2(1001, "hello"))

    end)

    -- 创建连接器
    dispatch(conn_m_, eid.network.make_connector, evpack:make_connector(module_id, "127.0.0.1", 8001))

end
```