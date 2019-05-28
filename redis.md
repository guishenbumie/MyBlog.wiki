1. redis cluster数据分布基于哈希槽，每个集群有16384个槽，每个key通过CRC16校验后对16384取模来决定放置哪个槽。

2. pipeline和mget的区别

||pipeline|mget|
|:-----|:-----|:-----|
|client|将多个命令缓存起来，缓冲区满了就发送|使用mget命令|
|proxy|既要处理一个client连接发来的多个命令；又要将到同一个下游redis server的命令缓存起来一起发送|拆key分发到不同redis server；需要等待、缓存mget中全部回复|
|redis|处理一个tcp连接发来的多个命令；处理完一个就发一个|一个命令中处理多个key；等所有key处理完后组装回复一起发送|
|img|![pipeline](https://github.com/guishenbumie/img/blob/master/wiki/pipeline.png)|![mget](https://github.com/guishenbumie/img/blob/master/wiki/mget.png)|

建议：利用pipeline代替mget，且控制一次请求的命令数量（建议50以内）