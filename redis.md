1. redis cluster数据分布基于哈希槽，每个集群有16384个槽，每个key通过CRC16校验后对16384取模来决定放置哪个槽。

2. pipeline和mget的区别

||pipeline|mget|
|:-----|:-----|:-----|
|client|将多个命令缓存起来，缓冲区满了就发送|使用mget命令|
|proxy|既要处理一个client连接发来的多个命令；又要将到同一个下游redis server的命令缓存起来一起发送|拆key分发到不同redis server；需要等待、缓存mget中全部回复|
|redis|处理一个tcp连接发来的多个命令；处理完一个就发一个|一个命令中处理多个key；等所有key处理完后组装回复一起发送|
|img|![pipeline](https://github.com/guishenbumie/img/blob/master/wiki/pipeline.png)|![mget](https://github.com/guishenbumie/img/blob/master/wiki/mget.png)|

建议：利用pipeline代替mget，且控制一次请求的命令数量（建议50以内）

3. redis几点建议：
* redis是异步单线程模型，如果有耗时长的命令可能会阻塞整个redis服务，在使用redis命令前要检查命令的时间复杂度，并且不要有大key，key不要超过10KB。
* redis不支持容量大的集群，如果需要容量大的可以考虑hbase。
* 控制key的生命周期，不要把redis当作垃圾桶。
* 打散过期时间，防止key的集中过期。
* 线上禁止keys/flushall等命令，会长时间阻塞服务。
* 尽量对一个key的请求的QPS降到1K一下，避免热key，可以通过拆热key实现。
* 

4. 