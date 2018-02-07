> 这个用例主要看下怎么初始化一个基于脚本的gsf app。
1. 构建，配置App
2. 添加需要依赖的内置Module
3. 添加控制脚本的Module
4. 编写脚本， 在脚本中输出hello,world!
<br/>

1. 
```c++
#include <core/application.h>
#include <core/event.h>

// 构建app
gsf::Application app;
// 构建app config, 具体的配置项可看结构内的定义。
gsf::AppConfig cfg;
// 通过app config 初始化app
app.init_cfg(cfg);
```
2.
```c++
#include <log/log.h>
#include <lua_proxy/lua_proxy.h>

// 创建log module
APP.create_module(new gsf::modules::LogModule);
// 创建lua proxy module 用于c++/lua的交互，和lua module的管理。
APP.create_module(new gsf::modules::LuaProxyModule);
```

3. 
```c++
class TestLuaModuleCtl
	: public gsf::Module
	, public gsf::IEvent
{
public:
	TestLuaModuleCtl()
		: Module("TestLuaModuleCtl")
	{}

	virtual ~TestLuaModuleCtl() {}

	void before_init()
	{
		luaproxy_m_ = APP.get_module("LuaProxyModule");
		assert(luaproxy_m_ != gsf::ModuleNil);
	}

	void init()
	{
		dispatch(luaproxy_m_
                     , eid::lua_proxy::create
                     , gsf::make_args(get_module_id(), "hello_world.lua"));
	}

private :
	uint32_t luaproxy_m_ = gsf::ModuleNil;
};

// 创建一个lua module 的c++代理， gsf中所有的lua module都需要一个c++代理，用于管理这个lua module的生命周期。
APP.create_module(new TestLuaModuleCtl);
```

4.
```lua
-- 将 hello_world.lua 脚本文件放置在可执行程序当前目录的 script目录下。
module = {
	before_init = function(dir) end,
	init = function() end,
	execute = function() end,
	shut = function() end,
	after_shut = function() end,
}

module.before_init = function(dir)
	local package_path = {}
	table.insert(package_path, dir .. "/common/?.lua")
	package.path = table.concat(package_path, ';')

	require "utils"
end

module.init = function()
	logInfo("test", "hello, gsf!")
end
```
<br/>

> 完整代码可在gsf_sample/hello_world 中查看。