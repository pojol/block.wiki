## Logger
> 好的日志输出能够帮助快速定位程序问题。

***

### interface 
* [print](https://github.com/pojol/gsf/wiki/Events#logger)
* [nodebug](https://github.com/pojol/gsf/wiki/Events#logger)

> 在gsf中提供了默认的 **日志分类** 接口
* 调试日志
  - DEBUG_LOG 主要用于编写程序的时候，或者在测试服务器中观察程序运行数据
* 诊断日志
  - INFO_LOG, WARN_LOG, ERR_LOG 在请求的入口&出口， 程序异常的时候， 启动关闭和配置的时候打印。 常开启
* 统计日志
  - RECORD_LOG 用于统计各项玩家的行为 

<br/>

> gsf在c++层中提供了默认的 **日志格式** ,如果需要填入参数则需要定义fmt, 这里假设有2个值可以这样  " {} {}" 定义， 具体请查看[fmtlib](https://github.com/fmtlib/fmt)文档。
```c++
// 诊断日志
// 接口
void INFO_LOG(std::string module_name, std::string reason, std::string _fmt, P&& ...values);

// 使用
APP.INFO_LOG("module", "reason")
APP.INFO_LOG("module", "reason", "fmt", value1, value2 ...); 
```

<br/>

> lua 层同样有log格式的封装
```lua
INFO_LOG(module, reason, values...)   --lua层打印日志更简单，并且可以打印table内容。
```

<br/>

> 这些策略由用户编写工具来实现
* 日志的监控&报警
* 日志的备份和删除
