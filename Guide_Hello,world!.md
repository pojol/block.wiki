
> mian.cpp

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

	void shut()
	{
		dispatch(luaproxy_m_
                     , eid::lua_proxy::destroy
                     , gsf::make_args(get_module_id()));
	}

private :
	uint32_t luaproxy_m_ = gsf::ModuleNil;
};

int main()
{
        // 构建app
	gsf::Application app;
        // 构建app config, 具体的配置项可看结构内的定义。
	gsf::AppConfig cfg;
        // 通过app config 初始化app
	app.init_cfg(cfg);

        // 创建log module
	APP.create_module(new gsf::modules::LogModule);
        // 创建lua proxy module 用于c++/lua的交互，和lua module的管理。
        APP.create_module(new gsf::modules::LuaProxyModule);
	
        // 创建一个lua module 的c++代理， gsf中所有的lua module都需要一个c++代理，用于管理这个lua module的生命周期。
        APP.create_module(new TestLuaModuleCtl);

        // 运行程序
	app.run();

	return 0;
}

```
> hello_world.lua 将脚本文件放置在 可执行程序当前目录的 script目录下。

```lua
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

module.execute = function()
end

module.shut = function()
end

module.after_shut = function()
end

```

> 完整代码可在gsf_sample/hello_world 中查看。