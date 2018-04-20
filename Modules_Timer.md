**Timer**
> 时钟模块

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
-- timer 标记
delayTag = 0

-- 向mailbox订阅 timer_arrive 消息
listen(eid.timer.timer_arrive, function(args)
	
	if delayTag == args[1] then
		DEBUG_LOG("timer", "arrive", "tag:" .. tostring(delayTag))
			
		dispatch(timerM_, eid.timer.delay_milliseconds, evpack:delay_milliseconds(delayTag, 1000))
	end
		
end)

-- 向timer模块申请一个 延时1000毫秒的timer
dispatch(timerM_, eid.timer.delay_milliseconds, evpack:delay_milliseconds(delayTag, 1000))
```

### 性能测试