> 这个用例主要看下怎么初始化一个基于脚本的block app。
>
> 完整代码位于 script/hello_world.lua


block 框架中的所有脚本都需要被一个c++ module代理，每个lua module 实际上就是一个lua状态机。

```c++
#include <core/application.h>
#include <core/event.h>

// 建立一个代理脚本的类
class TestLuaModule
	: public block::modules::LuaAdapterModule
{
public:
	TestLuaModule()
		: block::modules::LuaAdapterModule("TestLuaModule")
	{
		// 指定脚本的路径和文件名
		dir_ = "C:/github/blockSample/script";
		name_ = "hello_world.lua";
	}

private:
};

int main()
{
    // 构建App
    block::Application app;
    block::AppConfig cfg;
    APP.initCfg(cfg);

    // 将Module注册到App
    APP.createModule(new TestLuaModule);

    // 进入主循环
    APP.run();

    return 0;
}
```
2. lua

```c++
-- 创建一个lua module
module = {
	before_init = function(dir) end,
	init = function() end,
	execute = function() end,
	shut = function() end,
	after_shut = function() end,
}

module.init = function()
	self:logInfo("hello, gsf!")
end
```
