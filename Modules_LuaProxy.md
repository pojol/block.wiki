## LuaProxy
> 本模块主要代理了C++层和lua层的交互，使用 *sol2* 完成绑定，跨语言数据的传输使用二进制数据块， 数据格式化还是采用的Args但是在C++层的ArgsPtr不会传递到lua层（会导致内存释放问题）， 所以跨语言数据上的交互会经过一次pack,unpack过程。

### Interface
* [create](https://github.com/pojol/gsf/wiki/Events#luaproxy)
* [reload](https://github.com/pojol/gsf/wiki/Events#luaproxy)
* [destory](https://github.com/pojol/gsf/wiki/Events#luaproxy)

*** 

``` lua
一个最原始的lua module

module = {
	before_init = function(dir) end,
	init = function() end,
	execute = function() end,
	shut = function() end,
	after_shut = function() end,
}

-- 模块的入口函数, dir是脚本的路径。 所有的脚本编程都从这里开始
module.before_init = function(dir)
	local package_path = {}
	table.insert(package_path, dir .. "/common/?.lua")
	table.insert(package_path, dir .. "/protobuf/?.lua")
	package.path = table.concat(package_path, ';')

	require "event"
	require "event_list"

end
```

> 通常我会使用这样的一个模块管理一个合适粒度的数据块，比如 一个场景中的玩家数据， 拍卖行中的货物数据， 工会的数据等等等。。

> 数据和功能区分好，这样就能require 功能模块进来操作数据就好啦