步骤：

1. 先启动`nsqlookupd`，默认占用4161(http的)和4160（tcp的）两个端口，可以使用-http-address和-tcp-address可以修改。
2. 再启动`nsqd --lookupd-tcp-address=127.0.0.1:4160 -broadcast-address=127.0.0.1 -tcp-address=127.0.0.1:4150 -http-address=0.0.0.0:4151 -data-path=/tmp/nsqdata1`，-lookupd-tcp-address为nsqlookupq的ip和tcp的端口号，-broadcast-address这个ip会注册到nsqlookupq上，-data-path为消息持久化的位置。
3. 接着启动`nsqadmin --lookupd-http-address=127.0.0.1:4161`，admin通过http请求来查询相关信息。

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

var consumer *nsq.Consumer

type MyConsumer struct{}

//处理消息
func (*MyConsumer) HandleMessage(msg *nsq.Message) error {
	fmt.Println("consumer receive: ", msg.NSQDAddress, "message: ", string(msg.Body))
	return nil
}

//初始化消费者
func InitConsumer(topic, channel, addr string) {
	conf := nsq.NewConfig()
	conf.LookupdPollInterval = time.Second //重连时间
	var err error
	consumer, err = nsq.NewConsumer(topic, channel, conf)
	if err != nil {
		panic(err)
	}
	consumer.AddHandler(&MyConsumer{})

	//建立和nsqlookupd的连接
	if err := consumer.ConnectToNSQLookupd(addr); err != nil {
		panic(err)
	}
	fmt.Println("init consumer success")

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

func StopConsumer() {
	consumer.Stop()
	fmt.Println("stop consumer success")
}

func main() {
	InitConsumer("test", "test-channel", "127.0.0.1:4161")

	defer StopConsumer()

	for {
		time.Sleep(time.Second * 10)
	}
}
```