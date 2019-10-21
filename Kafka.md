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

&emsp;&emsp;消息的消费群组，每个消费者属于一个特定的Consumer Group，不指定的话属于默认的Consumer Group，这是Kafka实现消息的广播和单播的手段。一个Topic可以有多个Consumer Group。Topic的消息会复制（不是真的复制，是概念上的）到所有的Consumer Group，但每个 Consumer Group只会把消息发给该Consumer Group中的一个消费者。如果要实现广播，只要每个消费者有一个独立的Consumer Group就可以了。如果要实现单播只要所有的消费者在同一个Consumer Group。用Consumer Group还可以将消费者进行自由的分组而不需要多次发送消息到不同的Topic。

## 生产和消费

&emsp;&emsp;多个生产者将数据发送到Kafka中，Kafka将他们顺序存储，为了增加可伸缩性，Kafka将一个topic分成了多个partition，写入topic的消息会被平均分配到其中一个partition中，会为消息保存一个partition中一个唯一的id，就是偏移量offset。当存储或者性能不足时可通过增加partition实现横向扩展。Kafka会保留所有的消息，直到消息的保留时间（例如设置保留2天）结束。这样消费者可以自由决定如何读取消息，例如读取更早的消息，重新消费等。

&emsp;&emsp;消费者消费时是按照partition进行的，Kafka会保证一个消费者收到的消息中，来自同一个Partition的所有消息是有序的，而来自不 Partition的消息则不保证有序。Kafka会为每个Group保存一个偏移量，记录消费的位置。每个Group可以包含多个消费者，它们共同消费这个Topic。对于一个Consumer Group，一个Partition只能由Group中的一个消费者消费 。具体哪个消费者监听哪个Partition是由Kafka分配的。算法可以指定为Range或RoundRobin。

&emsp;&emsp;传统的消息队列最少提供两种消息模型，一种P2P，一种PUB/SUB，而Kafka提供了一个消费者组的概念，一个消息可以被多个消费者组消费，但是只能被一个消费者组里的一个消费者消费，这样当只有一个消费者组时就等同与P2P模型，当存在多个消费者组时就是PUB/SUB模型。

&emsp;&emsp;对于消息的消费，Kafka使用PULL模型，PULL模型可能造成消费者在没有消息的情况下盲等，这种情况下可以通过long polling机制缓解，而对于几乎每时每刻都有消息传递的流式系统，这种影响可以忽略。

## 关于at most once、at least once 和 exactly once

1. at most once：消息可能会丢失但绝不重复传输
2. at least once：消息绝不会丢失但是可能重复传输
3. exactly once：每一条消息只被传输一次

&emsp;&emsp;生产者和消费者都有这三种语义。

### 生产者

at most once：对于生产者来说，每发送一次消息，都会要求broker返回一个消息回执ack，RequiredAcks设置为NoResponse模式，表示没有ack，参数重发retries的设置也不会生效。

at least once：如果RequiredAcks设置为WaitForLocal或者WaitForAll，生产者在没有收到回执时会重发。

exactly once：使用PID和Sequence Number，每个生产者初始化时会被分配一个PID，对于每个PID，该生产者发送数据的每个[topic, partition]都对应一个从0开始单调递增的Sequence Number，Broker端在缓存中保存了Sequence Number，如果序号比缓存中的序号大于1则接收它，否则丢弃，这样防止消息重复提交（但是，以上只能保证单个生产者对于同一个[topic, partition]的exactly once语义。不保证同一个生产者一个topic下不同partition的幂等）。kafka支持了producer事务，对于producer和生产消息来说，如果是只有写，即一条消息要发送给多个topic，可以使用producer事务来保证要么都发送了，要么就都没有发送。如果有消费消息然后再发送给别的topic，最后提交offset，也可以使用producer事务来保证这一系列操作的原子性。比如消费者提交offset出现问题，导致consumer在重复消费消息的时候，生产者会重复的生产消息给另外的消费者。

### 消费者

at most once：消费者读到消息后，先进行offset的提交，然后再处理消息，如果消息处理到一半失败了，那这条消息就再也不会被消费了。

at least once：消费者读到消息后，先处理消息，再进行offset的提交，这时如果处理消息成功，但是在offset提交前服务崩溃了，在服务重启时这条消息会被重新消费。

exactly once：如果消费处理失败的话需要额外记录此条消息的offset，对于有顺序要求的消费来说，此时还得停止消费。下次再统一去消费这些处理失败的offset的消息；同样消费处理失败，也可以利用producer事务来保证，比如提交offset并且把offset发送到另一个topic中，来保证这一系列的原子性，消费处理失败了，则中断事务，offset就不会被发送到topic中，topic中保存的还是上次那个offset；如果消费处理成功，需要额外保存最新提交的offset到文件系统中，然后提交offset。这样不管offset提交成功还是失败，重启之后都可以从文件中拿到最新的offset；或者，消费处理成功的同时，比如db操作成功的同时，把offset写到db中，意思就是consumer将offset存储和其输出在相同的位置。然后提交offset。这样我的输出位置保存的也是最新最准确的offset。

[安装参考](https://juejin.im/post/5a67f7e7f265da3e3c6c4f8b)

[Kafka消息队列](https://www.cnblogs.com/bbgasj/p/4176915.html)