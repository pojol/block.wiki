## server
完整代码位于 script/echo



> server

```lua
module = {
    before_init = function(dir) end,
	init = function() end,
	execute = function() end,
	shut = function() end,
}

-- 接收器moduleID
acceptor_m_ = 0

module.before_init = function(dir)

    local package_path = {}
    table.insert(package_path, dir .. "/common/?.lua")
    package.path = table.concat(package_path, ';')

    require "utils"

	acceptor_m_ = APP:getModule("AcceptorModule")
	self:logInfo("[M]echo_server [F]before_init AcceptorModule id : " .. acceptor_m_)
end

module.init = function()
	-- 有新的连接
	listen(eid.network.new_connect, function(args)
		self:logInfo("[M]echo_server [Ev]new_connect fd : " .. args[1])
	end)

    -- 有断开的连接
	listen(eid.network.dis_connect, function(args)
		self:logInfo("[M]echo_server [Ev]dis_connect fd : " .. args[1])
	end)

    -- 收到新的数据
	listen(eid.network.recv, function(args)
		_fd = args[1]
		_msgid = args[2]

		self:logInfo("[M]echo_server [Ev]recv : " .. args[3])
		-- 向客户端发送数据
		dispatch(acceptor_m_, eid.network.send, _fd, 10002, "block!")
	end)

	-- 创建接收器
	dispatch(acceptor_m_, eid.network.tcp_make_acceptor, "127.0.0.1", 8001)

end
```



> client

```lua
module = {
    before_init = function(dir) end,
	init = function() end,
	execute = function() end,
	shut = function() end,
}

-- 连接器的moduleID
conn_m_ = 0

module.before_init = function(dir)
    local package_path = {}
    table.insert(package_path, dir .. "/common/?.lua")
    package.path = table.concat(package_path, ';')

    require "utils"

    conn_m_ = APP:getModule("ConnectorModule")
    self:logDebug("[M]echo_client [F]before_init ConnectorModule id : " .. conn_m_)
end

module.init = function()
    
    listen(eid.network.new_connect, function(args)
        dispatch(conn_m_, eid.network.send, args[1], 10001, "hello")
    end)

    listen(eid.network.recv, function(args)
        _fd = args[1]
		_msgid = args[2]

        dispatch(conn_m_, eid.network.send, _fd, 10001, "hello")
    end)

    -- 创建连接器
    dispatch(conn_m_, eid.network.tcp_make_connector, "127.0.0.1", 8001)
end
```

