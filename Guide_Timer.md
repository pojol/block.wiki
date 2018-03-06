> 这个用例可以初步了解下 消息的 *侦听* 和 *发送* ,以及内置模块的使用场景。

1. 获取内置模块ID
2. 侦听和发送消息
3. onTimer

> 完整代码位于 script/test_timer.lua

***

1.
```lua
-- 获得log module的id
log_m_ = APP:get_module("LogModule")
INFO_LOG("timer", "log module id", log_m_)

-- 获得timer module的id
timer_m_ = APP:get_module("TimerModule")
INFO_LOG("timer", "timer module id", timer_m_)
```

2.
```lua
-- module_id 侦听 eid.timer.timer_arrive 消息，如果触发则调用onTimer。
listen(module_id, eid.timer.timer_arrive, onTimer)

-- 向 timer_m_ 发送 eid.timer.delay_milliseconds 消息, 参数由evpack:delay_milliseconds打包， 返回table结构参数是timer_id
dispatch(timer_m_, eid.timer.delay_milliseconds, evpack:delay_milliseconds(module_id, 1000), function(args)
	millisecond_timer_id = args[1]
	DEBUG_LOG("timer", "timer id", millisecond_timer_id)
end)
```

3.
```lua
-- timer 被触发
function onTimer(args)

   -- 获得触发的timer_id
   timer_id = args[1]

   -- 一个模块可以触发多个timer，在这里可以用timer_id来区分
   if timer_id == millisecond_timer_id then
      INFO_LOG("timer", "arrive timer id : ", timer_id)
   end

end
```