&emsp;&emsp;Kafka是一种高吞吐量的分布式发布订阅消息系统，通过并行加载机制来统一线上和离线的消息处理，也通过集群来实现实时的消费。

![Kafka架构图](https://github.com/guishenbumie/img/blob/master/wiki/kafka.png)

## 基本概念

### 1. Broker

&emsp;&emsp;Kafka集群中的一台或多台服务器统称为Broker。

### 2. Topic

&emsp;&emsp;每条发布到Kafka的消息都有一个类别，这个类别被称为Topic。Topic的消息分开存储，但一个Topic的消息虽然保存于一个或多个broker上，但用户只需指定消息的Topic即可生产或消费数据而不必关心数据存于何处。

### 3. Partition

&emsp;&emsp;Topic物理上的分组，一个Topic可以分为多个Partition，每个Partition是一个有序的队列。Partition中的每条消息都会被分配一个有序的id（offset）。

### 4. Producer

&emsp;&emsp;消息的生产者，就是往Kafka发消息的客户端。

### 5. Consumer

&emsp;&emsp;消息的消费者，就是从Kafka取消息的客户端。

### 6. Consumer Group

&emsp;&emsp;消息的消费群组，每个consumer属于一个特定的消费群组，不指定的话属于默认的的消费群组，这是Kafka实现消息的广播和单播的手段。

## 生产和消费

&emsp;&emsp;多个生产者将数据发送到Kafka中，Kafka将他们顺序存储，为了增加可伸缩性，Kafka将一个topic分成了多个partition，写入topic的消息会被平均分配到其中一个partition中，会为消息保存一个partition中一个唯一的id，就是偏移量offset。当存储或者性能不足时可通过增加partition实现横向扩展。Kafka会保留所有的消息，直到消息的保留时间（例如设置保留2天）结束。这样消费者可以自由决定如何读取消息，例如读取更早的消息，重新消费等。

&emsp;&emsp;消费者消费时是按照partition进行的，Kafka会保证一个消费者收到的消息中，来自同一个Partition的所有消息是有序的，而来自不 Partition的消息则不保证有序。Kafka会为每个Group保存一个偏移量，记录消费的位置。每个Group可以包含多个消费者，它们共同消费这个Topic。对于一个Consumer Group，一个Partition只能由Group中的一个消费者消费 。具体哪个消费者监听哪个Partition是由Kafka分配的。算法可以指定为Range或RoundRobin。

[安装参考](https://juejin.im/post/5a67f7e7f265da3e3c6c4f8b)