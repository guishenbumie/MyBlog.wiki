1. redis cluster数据分布基于哈希槽，每个集群有16384个槽，每个key通过CRC16校验后对16384取模来决定放置哪个槽。

* [redis cluster分区实现原理](https://www.cnblogs.com/CoreXin/articles/5688019.html)

2. pipeline和mget的区别

||pipeline|mget|
|:-----|:-----|:-----|
|client|将多个命令缓存起来，缓冲区满了就发送|使用mget命令|
|proxy|既要处理一个client连接发来的多个命令；又要将到同一个下游redis server的命令缓存起来一起发送|拆key分发到不同redis server；需要等待、缓存mget中全部回复|
|redis|处理一个tcp连接发来的多个命令；处理完一个就发一个|一个命令中处理多个key；等所有key处理完后组装回复一起发送|
|img|![pipeline](https://github.com/guishenbumie/img/blob/master/wiki/pipeline.png)|![mget](https://github.com/guishenbumie/img/blob/master/wiki/mget.png)|

建议：利用pipeline代替mget，且控制一次请求的命令数量（建议50以内）

3. redis几点建议：
* redis是异步单线程模型，使用多路复用方式提高处理效率，如果有耗时长的命令可能会阻塞整个redis服务，在使用redis命令前要检查命令的时间复杂度，并且不要有大key，string的key不要超过10KB，hash/set/zset的元素不超过5000。
* redis不支持容量大的集群，如果需要容量大的可以考虑hbase。
* 控制key的生命周期，不要把redis当作垃圾桶。
* 打散过期时间，防止key的集中过期。
* 线上禁止keys/flushall等命令，会长时间阻塞服务。
* 尽量对一个key的请求的QPS降到1K一下，避免热key，可以通过拆热key实现。
* 使用scan替换keys，[关于scan的参考文章](http://doc.redisfans.com/key/scan.html)

4. 使用场景：
* 热点数据的缓存

最常见的redis使用场景，利用了redis访问快、支持的数据类型丰富等特性，结合使用expire来存热点数据。

* 限时业务

利用expire设置过期时间、过期删除的特性，常见的优惠活动、手机验证码等。

* 计数器

incrby命令可以实现原子性递增，可以运用于高并发的秒杀活动、分布式序列号的生成、限制一个手机号发多少条信息、一个接口请求多少次等场景。incr是incr key命令 = incrby key 1。string、hash和sorted set三个结构都提供了incr方法用于原子的自增操作。

string：显示一个手机号10分钟发了多少条消息，`set mobile_msg 0 EX 600`，每发一条消息，`incr mobile_msg`，同时过期清零。

hash：微博的点赞数、评论数和浏览数，`hmset weibo:123 like 0 comment 0 look 0`，每浏览一次，`hincrby look 1`。

sorted set：比如内推排行榜，`zadd neitui 1 A 2 B 3 C 4 D`，刚开始`zrevrank neitui 0 2`前两名是D和C，然后A内推了四个人`zincrby neitui 4 A`，再获取前两名，就是A和D了。

* 排行榜

关系型数据库对于排行榜的处理是一个薄弱点，但是redis的sorted set可以比较好的解决
```
//向有序集合中添加元素，并可以设置权重
zadd test_rank 3 aa
zadd test_rank 2 bb
zadd test_rank 4 cc
zadd test_rank 1 dd

//获取指定范围的元素集合，且是排好序的
zrangebyscore test_rank 2 4
>>>bb
   aa
   cc


//删除元素
zrem test_rank aa bb
```

* 分布式锁

利用redis单线程的特点，使用setnx命令，它和set的区别就是只有key不存在才set，并返回1，否则返回0

```
//上锁
while lock != 1
    lock = redis_client.setnx(lock_key, value)//也可以设置上过期时间，setnx是简化版，完整指令为set key val EX 60 XX, NX仅当key存在时才进行操作，XX仅当key不存在时才进行操作

//业务
doing()

//解锁
redis_client.delete(lock_key)
```
这里只是简单的伪代码，真正使用场景要考虑更多

* 延时操作

* 分页、模糊搜索

zrangebylex
```
redis> ZADD myzset 0 a 0 b 0 c 0 d 0 e 0 f 0 g
(integer) 7

redis> ZRANGEBYLEX myzset - [c
1) "a"
2) "b"
3) "c"

redis> ZRANGEBYLEX myzset - (c
1) "a"
2) "b"

redis> ZRANGEBYLEX myzset [aaa (g
1) "b"
2) "c"
3) "d"
4) "e"
5) "f"
```

* 好友关系存储

利用set结构，可以对两个人的set的值做交集获得共同好友，做并集获得所有好友等。
对于用户A，将他关注的用户id和他的所有粉丝（关注A的人）的id放在两个set中，A:follow（A关注的人），A:fans（A的粉丝），使用sinter命令可以根据A:follow和A:fans两个set的交集得到与A互相关注的人的列表，当A进入B用户的主页时，通过A:follow和B:follow交集得到A、B同时关注的人，通过A:follow和B:fans的交集获得A关注的人同时是B的粉丝，A:fans和B:fans的交集获得同时粉这俩人的人。

* 最新消息

使用redis的lpush命令，在队列的头插入元素，可以按照时间降序对消息队列进行管理，然后通过lrange命令取出最新的消息。

* 消息队列

redis中的list是双向链表，可以应用于消息队列（生产者/消费者模型），生产者使用lpush放消息，消费者使用rpop拿消息，且可以保证消息的有序性，如果想实现带优先级的也可以使用sorted set。pub/sub功能也可以用作发布者/订阅者模型的消息。

* 倒排索引

倒排索引是构造搜索功能的最常见方式，在 Redis中可以通过set进行建立倒排索引，天津可以根据前缀拆成天、天津、t、ti、tia、tian、tianj、tianjin这几个索引，然后设置key为index:天、index:天津...index:tianjin这几个key，value都存天津，搜索时通过关键词就可以搜出天津。