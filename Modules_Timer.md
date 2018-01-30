**Timer**
> 时钟模块

***

### interface
* [delay_milliseconds](https://github.com/pojol/gsf/wiki/Events#timer)
* [delay_day](https://github.com/pojol/gsf/wiki/Events#timer)
* [delay_month](https://github.com/pojol/gsf/wiki/Events#timer)
* [remove_timer](https://github.com/pojol/gsf/wiki/Events#timer)
* [timer_arrive](https://github.com/pojol/gsf/wiki/Events#timer)

***

```lua
-- 监听timer到达事件
listen(module_id, eid.timer.timer_arrive, function(args) 
      _timer_id = args[1]
      if _timer_id == millisecond_timer_id then
            print("on timer " .. _timer_id)
      end
end)

-- 创建一个timer 1000毫秒后触发
millisecond_timer_id = dispatch(timer_m_, eid.timer.delay_milliseconds, evpack:delay_milliseconds(module_id, 1000))[1]
```