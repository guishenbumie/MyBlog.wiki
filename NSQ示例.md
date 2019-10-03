生产者示例代码：

```
import (
	"bufio"
	"fmt"
	"os"

	"github.com/nsqio/go-nsq"
	"github.com/pkg/errors"
)

var producer *nsq.Producer

func InitProducer(addr string) {
	var err error
	producer, err = nsq.NewProducer(addr, nsq.NewConfig())
	if err != nil {
		panic(err)
	}
	fmt.Println("init producer success")
}

func StopProducer() {
	producer.Stop()
	fmt.Println("stop producer")
}

func Produce(topic, msg string) error {
	if producer == nil {
		return errors.New("producer is nil")
	}
	if msg == "" { //发布空字符串会报错
		return errors.New("msg is nil")
	}
	return producer.Publish(topic, []byte(msg)) //发布消息
}

func main() {
	//初始化生产者
	addr := "127.0.0.1:4150"
	InitProducer(addr)

	running := true

	reader := bufio.NewReader(os.Stdin)

	for running {
		data, _, _ := reader.ReadLine()
		msg := string(data)
		if msg == "stop" {
			running = false
		}

		if err := Produce("test", msg); err != nil {
			fmt.Println(err)
		}
	}

	//关闭生产者
	StopProducer()
}
```

消费者示例代码：

```
import (
	"fmt"
	"time"

	"github.com/nsqio/go-nsq"
)

type MyConsumer struct{}

//处理消息
func (*MyConsumer) HandleMessage(msg *nsq.Message) error {
	fmt.Println("consumer receive: ", msg.NSQDAddress, "message: ", string(msg.Body))
	return nil
}

//初始化消费者
func InitConsume(topic, channel, addr string) {
	conf := nsq.NewConfig()
	conf.LookupdPollInterval = time.Second //重连时间
	cons, err := nsq.NewConsumer(topic, channel, conf)
	if err != nil {
		panic(err)
	}
	cons.AddHandler(&MyConsumer{})

	//建立和nsqlookupd的连接
	if err := cons.ConnectToNSQLookupd(addr); err != nil {
		panic(err)
	}

	////建立和多个nsqlookupd的连接
	//if err := cons.ConnectToNSQLookupds([]string{"127.0.0.1:4150", "127.0.0.1:4152"}); err != nil {
	//	panic(err)
	//}

	////建立和单个nsqd的连接
	//if err := cons.ConnectToNSQD("127.0.0.1:4150"); err != nil {
	//	panic(err)
	//}

	////建立和多个nsqd的连接
	//if err := cons.ConnectToNSQDs([]string{"127.0.0.1:4150", "127.0.0.1:4152"}); err != nil {
	//	panic(err)
	//}
}

func main() {
	InitConsume("test", "test-channel", "127.0.0.1:4161")
	for {
		time.Sleep(time.Second * 10)
	}
}
```