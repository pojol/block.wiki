**Module**

> 在框架中所有的逻辑节点都是一个Module， 他们之间互相不能直接访问。每一个Module在集群中都拥有一个自己的唯一ID，和如下的状态。

* before_init
* init
* execute
* shut
* after_shut

> 当App创建一个Module的时候会先调用before_init完成初始化前的准备，然后调用init进行初始化，最后进入到进程的主循环（execute）中。
当Module需要从App中卸载时会一次调用shut完成退出逻辑，调用after_shut实现Module的真正退出。

* frame
> 每次Module的状态切换都会跨过一个App::Frame