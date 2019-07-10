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