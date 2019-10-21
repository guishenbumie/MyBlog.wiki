## 使用默认Consumer Group

生产者示例代码：

```
import (
	"bufio"
	"fmt"
	"os"

	"github.com/Shopify/sarama"
)

var producer sarama.AsyncProducer

func InitProducer(broker string) {
	conf := sarama.NewConfig()
	conf.Producer.Retry.Max = 3//设置发送失败的重试最大次数
	conf.Producer.RequiredAcks = sarama.WaitForAll//等待服务器所有副本都保存成功后的响应
	conf.Producer.Partitioner = sarama.NewRandomPartitioner//随机向partition发送消息

	//是否等待成功和失败后的响应,只有上面的RequireAcks设置不是NoReponse这里才有用
	conf.Producer.Return.Successes = true
	conf.Producer.Return.Errors = true

	conf.Version = sarama.V0_10_0_1//设置使用的kafka版本

	var err error
	producer, err = sarama.NewAsyncProducer([]string{broker}, conf)
	if err != nil {
		panic(err)
	}
	fmt.Println("init producer success")
}

func StopProducer() {
	producer.AsyncClose()
	fmt.Println("stop producer")
}

func main() {
	//初始化生产者
	broker := "127.0.0.1:9092"//broker的地址
	InitProducer(broker)

	//关闭生产者
	defer StopProducer()

	msg := &sarama.ProducerMessage{
		Topic: "test_topic",
		Key:   sarama.StringEncoder("go_test"),
	}

	running := true

	reader := bufio.NewReader(os.Stdin)

	for running {
		data, _, _ := reader.ReadLine()
		val := string(data)
		if val == "stop" {
			running = false
		}

		msg.Value = sarama.ByteEncoder(val)

		//发送到队列
		producer.Input() <- msg

		//获取返回值
		select {
		case suc := <-producer.Successes():
			fmt.Printf("offset:%d, ts:%s\n", suc.Offset, suc.Timestamp.String())
		case fail := <-producer.Errors():
			fmt.Printf("err:%s\n", fail.Error())
		}
	}
}
```

消费者示例代码：

```
import (
	"fmt"

	"github.com/Shopify/sarama"
)

var consumer sarama.Consumer
var partition sarama.PartitionConsumer

func InitConsumer(broker []string, topic string) {
	conf := sarama.NewConfig()
	conf.Version = sarama.V0_10_0_1//设置使用的kafka版本

	var err error
	consumer, err = sarama.NewConsumer(broker, conf)

	if err != nil {
		panic(err)
	}
	fmt.Println("init consumer success")

	partition, err = consumer.ConsumePartition(topic, 0, sarama.OffsetOldest)
	if err != nil {
		panic(err)
	}
	fmt.Println("init partition success")
}

func StopConsumer() {
	consumer.Close()
	fmt.Println("stop consumer success")
	partition.Close()
	fmt.Println("stop partition success")
}

func main() {
	broker := []string{
		"127.0.0.1:9092",
	}
	InitConsumer(broker, "test_topic")

	defer StopConsumer()

	for {
		select {
		case msg := <-partition.Messages():
			fmt.Printf("msg offset:%d, partition:%d, ts:%s, value:%s\n",
				msg.Offset, msg.Partition, msg.Timestamp.String(), string(msg.Value))
		case err := <-partition.Errors():
			fmt.Printf("err:%s\n", err.Error())
		}
	}
}
```

## 使用offset

生产者示例代码：

```
import (
	"bufio"
	"fmt"
	"os"
	"os/signal"

	"github.com/Shopify/sarama"
)

var producer sarama.AsyncProducer

func InitProducer(broker string) {
	conf := sarama.NewConfig()
	conf.Producer.Retry.Max = 3                             //设置发送失败的重试最大次数
	conf.Producer.RequiredAcks = sarama.WaitForAll          //等待服务器所有副本都保存成功后的响应
	conf.Producer.Partitioner = sarama.NewRandomPartitioner //随机向partition发送消息

	//是否等待成功和失败后的响应,只有上面的RequireAcks设置不是NoReponse这里才有用
	conf.Producer.Return.Successes = true
	conf.Producer.Return.Errors = true

	conf.Version = sarama.V0_10_0_1 //设置使用的kafka版本

	var err error
	producer, err = sarama.NewAsyncProducer([]string{broker}, conf)
	if err != nil {
		panic(err)
	}
	fmt.Println("init producer success")
}

func StopProducer() {
	producer.AsyncClose()
	fmt.Println("stop producer")
}

func main() {
	//初始化生产者
	broker := "127.0.0.1:9092" //broker的地址
	InitProducer(broker)

	//关闭生产者
	defer StopProducer()

	msg := &sarama.ProducerMessage{
		Topic: "test_topic",
		Key:   sarama.StringEncoder("go_test"),
	}

	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, os.Interrupt)

	running := true

	reader := bufio.NewReader(os.Stdin)

	for running {
		select {
		case sig := <-sigChan:
			fmt.Printf("%v producer\n", sig)
			running = false
		default:
			data, _, _ := reader.ReadLine()
			val := string(data)

			msg.Value = sarama.ByteEncoder(val)

			//发送到队列
			producer.Input() <- msg

			//获取返回值
			select {
			case suc := <-producer.Successes():
				fmt.Printf("offset:%d, ts:%s\n", suc.Offset, suc.Timestamp.String())
			case fail := <-producer.Errors():
				fmt.Printf("err:%s\n", fail.Error())
			}
		}
	}
}
```

消费者示例代码：

```
import (
	"fmt"
	"os"
	"os/signal"

	"github.com/Shopify/sarama"
)

func main() {
	broker := []string{
		"127.0.0.1:9092",
	}

	version, err := sarama.ParseKafkaVersion("2.3.0") //指定Kafka版本
	if err != nil {
		panic(err)
	}

	conf := sarama.NewConfig()
	conf.Version = version

	consumer, err := sarama.NewConsumer(broker, conf)
	if err != nil {
		panic(err)
	}
	defer func() {
		consumer.Close()
	}()

	//查看topic和下面的partition
	topics, _ := consumer.Topics()
	fmt.Printf("topics: %v\n", topics)
	for _, topic := range topics {
		partitions, _ := consumer.Partitions(topic)
		fmt.Printf("topic: %v, partitions: %v\n", topic, partitions)
	}

	//新建一个client
	client, err := sarama.NewClient(broker, conf)
	if err != nil {
		panic(err)
	}
	defer client.Close()

	//新建offsetManager
	offsetManager, err := sarama.NewOffsetManagerFromClient("test_group", client)
	if err != nil {
		panic(err)
	}
	defer offsetManager.Close()

	//创建一个第2分区的offsetManager，每个partition都维护了自己的offset
	partitionOffsetManager, err := offsetManager.ManagePartition("test_topic", 2)
	if err != nil {
		panic(err)
	}
	defer partitionOffsetManager.Close()

	fmt.Println("consumer init success")

	//第一次的offset从kafka获取(发送OffsetFetchRequest)，之后从本地获取，由MarkOffset()得来
	nextOffset,_:= partitionOffsetManager.NextOffset()

	//创建一个分区consumer，从上次提交的offset开始进行消费
	partitionConsumer, err := consumer.ConsumePartition("test_topic", 2, nextOffset+1)
	if err != nil {
		panic(err)
	}
	defer func() {
		partitionConsumer.Close()
	}()

	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, os.Interrupt)

	running := true

	for running {
		select {
		case sig := <-sigChan:
			fmt.Printf("%v consumer\n", sig)
			running = false
		case msg := <-partitionConsumer.Messages():
			fmt.Printf("msg offset:%d, partition:%d, ts:%s, value:%s\n",
				msg.Offset, msg.Partition, msg.Timestamp.String(), string(msg.Value))
			//拿下一个offset
			nextOffset, _ := partitionOffsetManager.NextOffset()
			//提交offset，默认提交到本地缓存，每秒钟往broker提交一次（可以设置）
			partitionOffsetManager.MarkOffset(nextOffset+1, "")
		}
	}
}
```

## 使用Consumer Group

生产者示例代码：

```
import (
	"bufio"
	"fmt"
	"os"

	"github.com/Shopify/sarama"
)

var producer sarama.AsyncProducer

func InitProducer(broker string) {
	conf := sarama.NewConfig()
	conf.Producer.Retry.Max = 3//设置发送失败的重试最大次数
	conf.Producer.RequiredAcks = sarama.WaitForAll//等待服务器所有副本都保存成功后的响应
	conf.Producer.Partitioner = sarama.NewRandomPartitioner//随机向partition发送消息

	//是否等待成功和失败后的响应,只有上面的RequireAcks设置不是NoReponse这里才有用
	conf.Producer.Return.Successes = true
	conf.Producer.Return.Errors = true

	conf.Version = sarama.V0_10_0_1//设置使用的kafka版本

	var err error
	producer, err = sarama.NewAsyncProducer([]string{broker}, conf)
	if err != nil {
		panic(err)
	}
	fmt.Println("init producer success")
}

func StopProducer() {
	producer.AsyncClose()
	fmt.Println("stop producer")
}

func main() {
	//初始化生产者
	broker := "127.0.0.1:9092"//broker的地址
	InitProducer(broker)

	//关闭生产者
	defer StopProducer()

	msg := &sarama.ProducerMessage{
		Topic: "test_topic",
		Key:   sarama.StringEncoder("go_test"),
	}

	running := true

	reader := bufio.NewReader(os.Stdin)

	for running {
		data, _, _ := reader.ReadLine()
		val := string(data)
		if val == "stop" {
			running = false
		}

		msg.Value = sarama.ByteEncoder(val)

		//发送到队列
		producer.Input() <- msg

		//获取返回值
		select {
		case suc := <-producer.Successes():
			fmt.Printf("offset:%d, ts:%s\n", suc.Offset, suc.Timestamp.String())
		case fail := <-producer.Errors():
			fmt.Printf("err:%s\n", fail.Error())
		}
	}
}
```

消费者示例代码：

```
import (
	"context"
	"fmt"

	"github.com/Shopify/sarama"
)

type ConsumerHandler struct{}

func (ch *ConsumerHandler) Setup(session sarama.ConsumerGroupSession) error {
	return nil
}

func (ch *ConsumerHandler) Cleanup(session sarama.ConsumerGroupSession) error {
	return nil
}

func (ch *ConsumerHandler) ConsumeClaim(session sarama.ConsumerGroupSession, claim sarama.ConsumerGroupClaim) error {
	for msg := range claim.Messages() {
		fmt.Printf("msg claimed: key=%s, value=%v, topic=%s, partition=%v, offset=%v\n",
			string(msg.Key), string(msg.Value), msg.Topic, msg.Partition, msg.Offset)
		session.MarkMessage(msg, "")
	}
	return nil
}

var (
	consumerGroup sarama.ConsumerGroup
	consumer      *ConsumerHandler
	ctx           context.Context
)

func InitConsumerGroup(broker []string, groupId string) {
	version, err := sarama.ParseKafkaVersion("2.3.0")//指定Kafka版本
	if err != nil {
		panic(err)
	}

	conf := sarama.NewConfig()
	conf.Version = version

	consumerGroup, err = sarama.NewConsumerGroup(broker, groupId, conf)

	if err != nil {
		panic(err)
	}

	consumer = new(ConsumerHandler)
	ctx = context.Background()
	fmt.Println("init consumer group success")
}

func StopConsumerGroup() {
	consumerGroup.Close()
	fmt.Println("stop consumer group success")
}

func main() {
	broker := []string{
		"127.0.0.1:9092",
	}
	InitConsumerGroup(broker, "test_group_id")//多个实例即使groupId一样，也不会进行重复消费

	defer StopConsumerGroup()

	topic := []string{
		"test_topic",
	}

	for {
		if err := consumerGroup.Consume(ctx, topic, consumer); err != nil {
			fmt.Printf("consumer msg error, err=%v\n", err)
		}
	}
}
```