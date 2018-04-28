**Timer**
> 定时器

***

### 事件接口
* exec
* delay
* remove

***

### 用例
#### c++
```c++
   // 按毫秒延时
   auto _timerID = DELAY(block::utils::delay_milliseconds(1000), [=](){
      // arrived
   });

   // 隔天延时（6点10分时触发
   auto _timerID = DELAY(block::utils::delay_day(6, 10), [=](){
      // arrived
   });
```
#### lua
```lua
   -- 按毫秒延时
   _timerID = self:delay(1000, function() 
      -- arrived
   end)

   -- 删除某个timer
   self:delayRmv(_timerID)
```
***
### 性能测试
* delay_milliseconds
* remove_timer
***

### 注意事项
* timer 的最低触发时间和最大最小误差值 = app.tick_count