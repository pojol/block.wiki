**Args** 是框架中所有事件交互的参数类型

> 它的本质是一个内存区块，由Bytes和读写指针组成，当args长度不足的时候会成倍增长。
```c++
/*
	int          string          list
	+---+-------+---+---+-------+---+---+-------+-----------+ small cache = 64
	|tag|content|tag|len|content|tag|len|content|000000000... resize cache = original * 2
	+---+-------+---+---+-------+---+---+-------+-----------+
*/
```

# Interface

### push_
> 添加一个字段

### pop_
> 弹出一个字段

### get_tag
> 获得当前读指针指向的字段类型

### get_size
> 获得args数据块的实际大小

### get_params_count
> 获得args的字段数量

### to_string
> 调试用，打印出args中参数内容