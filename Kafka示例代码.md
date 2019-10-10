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
	conf.Producer.Retry.Max = 3
	conf.Producer.RequiredAcks = sarama.WaitForAll
	conf.Producer.Return.Successes = true
	conf.Producer.Return.Errors = true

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
	conf.Consumer.Return.Errors = true

	var err error
	consumer, err = sarama.NewConsumer(broker, conf)
	//consumer, err = sarama.NewConsumerGroup(broker, groupId, conf)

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

## 使用Consumer Group

生产者示例代码：

```

```

消费者示例代码：

```

```