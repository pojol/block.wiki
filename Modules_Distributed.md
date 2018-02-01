## Distributed
> 这个模块主要用于支持分布式相关的逻辑，目前包含了 *coordinator* 以及 *node*

### Interface
* [coordinat_regist](https://github.com/pojol/gsf/wiki/Events#distributed)
* [coordinat_unregit](https://github.com/pojol/gsf/wiki/Events#distributed)
* [coordinat_adjust_weight](https://github.com/pojol/gsf/wiki/Events#distributed)
* [coordinat_select](https://github.com/pojol/gsf/wiki/Events#distributed)
* node_create 
* node_regist

### coordinator
> 负载均衡模块

### node
> 分布式节点代理模块，当需要处理分布式业务的时候只需引入这个模块就可以使用event::distributed区间的事件了。
<br/>
<br/>

```lua
-- 使用gsf的module来模拟bigworld的分布式架构
                             db +---+------+
                                    ^ pull data 7.
                                    |
 root  +-+----------------------+-+ |
         ^                   5. ^ select db
         |                      |   |
         |                      |   |
         |                      |   |
      2. |auth & select game 6. | db|info
         |                      v   v
login  +-+------+            +------+-+ game
       3. ^req_login
          |                     ^
       1. vsucc & game info     | login 4.
                                |
client +------------------------+-------+
```
> 这其中任意一个节点都可以是多个，部署在多台物理机上 （root 在没有完成 *选主* 逻辑前暂时只支持一个

> *coordinat_select* 这个命令在 2, 5 使用，被用于挑选合适自己的 game节点 和db节点

> 这其中db, game节点需要被其他节点select， 所以必须使用 *coordinat_regist* 将自身注册到root，使用 *coordinat_adjust_weight* 调整自己在root的权重

> 在这套架构中不太推荐将数据同步到所有的Node上，当一个业务节点crash可以通过db的redis进行灾备工作，所有这个节点的用户会被踢出。 后续可以尝试重启这个业务节点进行恢复（在恢复前重登的玩家会被调整到其他节点）。 在 *选主* 逻辑完成前root节点crash是不可恢复的。