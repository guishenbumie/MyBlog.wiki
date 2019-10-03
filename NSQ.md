&emsp;&emsp;NSQ是一个基于Go语言的分布式实时消息平台。NSQ具有分布式、去中心化的拓扑结构，该结构具有无单点故障、故障容错、高可用性以及能够保证消息的可靠传递的特征。NSQ非常容易配置和部署，且具有最大的灵活性，支持众多消息协议。

## 特性

1. nsq采用内存+硬盘模式，当内存达到一定程度时就会将数据持久化到硬盘中，如果将--mem-queue-size设置为0，所有的消息都会持久化到硬盘中；服务器即使重启，也会将当时在内存中的消息先持久化。
2. 消息是没有顺序的。
3. 使用http或tcp方式都可以发送消息。
4. nsq节点相对独立，各节点没有复制或者集群的关系。
5. topic的长度有限制，消息体的大小也有限制。
6. nsq只能保证消息的“at least once”，至于“exactly once”需要业务去配合实现，例如通过messageId来判断消息是否被消费过。

### 优点

1. 部署方便，没有任何环境依赖，直接启动就可以。
2. 配置方便，没有过多的配置依赖，简单的配置就可以使用。
3. 性能高。
4. 消息不存在丢失的情况。

### 缺点

1. 消息无顺序。
2. 节点之间没有消息复制。

## 基础组件

### nsqd

&emsp;&emsp;一个负责接收、排队、转发消息到客户端的守护进程。主要负责message的收发、队列的维护。nsqd会默认监听一个tcp端口(4150)和一个http端口(4151)以及一个可选的https端口。

* topic可以理解为人为定义的一种消息类型，当程序第一次发布带有topic的消息时，如果topic不存在，则会在nsqd中创建。生产者和topic是一一对应的关系。
* 对订阅了同一个topic，同一个channel的消费者使用负载均衡策略（不是轮询），channel组与消费者相关，可以看作是一个“队列”
* 只要channel存在，即使没有该channel的消费者，也会将生产者的message缓存到队列中
* 保证队列中的message至少会被消费一次，即使nsqd退出，也会将队列中的消息暂存磁盘上
* 限定内存占用，能够配置nsqd中每个channel队列在内存中缓存的message数量，一旦超出，message将被缓存到磁盘中
* topic，channel一旦建立，将会一直存在，要及时在管理台或者用代码清除无效的topic和channel，避免资源的浪费
* 同一topic、同一channel下的多个消费者，不会消费到同一message，可以理解为多个消费者之间进行了负载均衡。同一topic、不同channel下的两个消费者，可以消费到一模一样的message，多个消费者之间相互独立，完全没有影响。

![官方图](https://image-static.segmentfault.com/338/325/3383256184-58ff49e3526a9_articlex)

### nsqlookupd

&emsp;&emsp;管理拓扑信息并提供最终一致性的发现服务的守护进程。客户端通过查询 nsqlookupd 来发现指定话题（topic）的生产者，并且 nsqd 节点广播话题（topic）和通道（channel）信息。nsqlookupd就是中心管理服务，它使用tcp(默认端口4160)管理nsqd服务，使用http(默认端口4161)管理nsqadmin服务。同时为客户端提供查询功能。

* 唯一性，在一个Nsq服务中只有一个nsqlookupd服务。当然也可以在集群中部署多个nsqlookupd，但它们之间是没有关联的。
* 去中心化，即使nsqlookupd崩溃，也会不影响正在运行的nsqd服务
* 充当nsqd和naqadmin信息交互的中间件
* 提供一个http查询服务，给客户端定时更新nsqd的地址目录 

### nsqadmin

&emsp;&emsp;一套Web用户界面，可实时查看集群的统计数据和执行各种各样的管理任务。

* 提供一个对topic和channel统一管理的操作界面以及各种实时监控数据的展示，界面设计的很简洁，操作也很简单
* 展示所有message的数量
* 能够在后台创建topic和channel
* nsqadmin的所有功能都必须依赖于nsqlookupd，nsqadmin只是向nsqlookupd传递用户操作并展示来自nsqlookupd的数据

## 生产者和消费者

&emsp;&emsp;生产者直连nsqd发送message。

&emsp;&emsp;消费者直连nsqd；或者通过http查询nsqlookupd获取在nsqlookupd上所有的nsqd的连接地址，然后分别和这些nsqd建立连接。

1. nsqd节点会向nsqlookd节点广播它的位置信息，nsqlookd注册信息到自己的节点上。
2. 生产者和本地的nsqd建立连接。
3. 消费者直连或者通过nsqlookupd会发现这些nsqd节点，包括节点的topic，并订阅各个nsqd的host信息。
4. 生产者向nsqd发送一个带有topic和消息体的PUB的命令。topic会对消息进行copy，并多路发送到各个channel中，
5. channel中的每条消息会被放到队列中，直到消息被消费掉；如果队列占用的内存超出限制，消息会被写到硬盘中。

### memoryMsgChan和backendMsgChan
&emsp;&emsp;memoryMsgChan是内存缓冲区，backendMsgChan是磁盘优先级队列。

### 生产者
&emsp;&emsp;生产者可通过http或者tcp方式向nsqd生产消息，但是需要执行topic。nsqd在接收生产者发送过来的消息时，会先将消息写入topic的内存缓冲区memoryMsgChan中。如果生产的过快或者消费的不及时，造成消息积压，当内存缓冲区满了的时候，生产者会通过backendMsgChan将数据直接写入到磁盘中。memoryMsgChan、backendMsgChan中的消息各自保有原有的先后顺序，但是他们两者间丢失了相互的先后顺序，所以nsqd本身是不保证消息的有序性的。

### 消费者
&emsp;&emsp;消费者通过tcp和nsqd建立连接，需要指定topic和channel订阅topic的消息进行消费，nsqd接收到消费者的SUB（订阅）请求后，会找到指定的topic下的channel，如果channel不存在会新建一个新的channel，并通过channel中的memoryMsgChan和backendMsgChan向消费者发送消息，消费者会优先消费memoryMsgChan中的消息，如果消费过快或者生产不及时导致memoryMsgChan中没有数据会直接消费backendMsgChan中的数据。

## NSQ的at least once

&emsp;&emsp;当消息发送给消费者时，会将消息和消息的超时时间存储到优先级队列中，消费者收到该消息会回复FIN（处理成功）、REQ（消息处理失败，重新入队再次处理）、TOUCH（重置消息的timeout时间），如果消费者没有收到消息或者收到消息后没有进行任何回复，到了消息的超时时间，nsqd会将超时的消息重新入队，再次发送给客户端。

[NSQ最简单实用范例](https://juejin.im/post/5bcd9c13e51d457aba5e74f5)

[NSQ介绍+例子](https://lihaoquan.me/2016/6/20/using-nsq.html)