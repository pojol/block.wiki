**Timer**
> 定时器

***

### 事件接口
* [delay_milliseconds](https://github.com/pojol/gsf/wiki/Events#timer)
* [delay_day](https://github.com/pojol/gsf/wiki/Events#timer)
* [delay_month](https://github.com/pojol/gsf/wiki/Events#timer)
* [remove_timer](https://github.com/pojol/gsf/wiki/Events#timer)
* [timer_arrive](https://github.com/pojol/gsf/wiki/Events#timer)

***

### 用例
```lua

delayTag = 0   -- timer 标记

-- 向mailbox订阅 timer_arrive 消息
listen(eid.timer.timer_arrive, function(args)
	
	if delayTag == args[1] then
		DEBUG_LOG("timer", "arrive", "tag:" .. tostring(delayTag))
	        -- 模拟循环定时器
		dispatch(timerM_, eid.timer.delay_milliseconds, delayTag, 1000)
	end
		
end)

-- 向timer模块申请一个 延时1000毫秒的timer
dispatch(timerM_, eid.timer.delay_milliseconds, delayTag, 1000)

-- 从模块中移除一个定时器
-- dispatch(timerM_, eid.timer.remove_timer, delayTag)
```
***
### 性能测试
* delay_milliseconds
* remove_timer
***

### 注意事项
* timer 的最低触发时间和最大最小误差值 = app.tick_count