
> mian.cpp

```c++
class TestLuaModule
	: public gsf::Module
	, public gsf::IEvent
{
public:
	TestLuaModule()
		: Module("TestLuaModule")
	{}

	virtual ~TestLuaModule() {}

	void before_init()
	{
		luaproxy_m_ = APP.get_module("LuaProxyModule");
		assert(luaproxy_m_ != gsf::ModuleNil);
	}

	void init()
	{
		dispatch(luaproxy_m_
                     , eid::lua_proxy::create
                     , gsf::make_args(get_module_id(), "test_timer.lua"));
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
	gsf::Application app;
	gsf::AppConfig cfg;
	app.init_cfg(cfg);

	APP.create_module(new gsf::modules::LogModule);
	APP.create_module(new gsf::modules::TimerModule);
        APP.create_module(new gsf::modules::LuaProxyModule);
	
        APP.create_module(new TestLuaModule);

	app.run();

	return 0;
}

```
> test.lua

```lua
module = {
	before_init = function(dir) end,
	init = function() end,
}

module.before_init = function(dir)
	local package_path = {}
	table.insert(package_path, dir .. "/common/?.lua")
	table.insert(package_path, dir .. "/protobuf/?.lua")
	package.path = table.concat(package_path, ';')

	require "utils"
end

module.init = function()
	print("hello, gsf!")
end

```