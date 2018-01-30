**Timer**
> 时钟模块

***

## Interface
|事件名|注释|参数列表|事件类型|返回值|状态|
|:----|:----|:----|:----|:----|:----
|delay_milliseconds| 延时若干秒触发| module_id, milliseconds| dispatch| timer_id | ✔ |
|delay_day| 延时一天触发|module_id, hour, minute| dispatch | timer_id | ✖
|delay_month| 延时一月触发|module_id, day, hour, minute| dispatch| timer_id | ✖
|remove_timer| 从Timer列表中移除某个Timer| timer_id | dispatch | succ | ✔
|timer_arrive| 触发Timer | nil | listen | timer_id|✔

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