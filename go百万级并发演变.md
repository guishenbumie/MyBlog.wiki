1. go语言最大的优势在于能够支持百万级高并发，最关键的在于go使用了比线程更轻量级的类似与协程的goroutine，每一个goroutine初始分配的栈空间只有2k，开启一个goroutine方式很简单：
```
func main() {
	go func(s string) {
		fmt.Println(s)
	}("hello world!")
}
```
&emsp;&emsp;关键字go后面加上方法，第一种处理请求的方式就是每收到一个请求，开启一个goroutine，并且该goroutine处理请求，直到请求处理完成：
```
func main() {
	router := gin.Default()
	router.Handle("POST", "/submit", submit)
	router.Run(":8080")
}

func submit(ctx *gin.Context) {
	if err := ctx.Request.ParseForm(); err != nil {
		ctx.String(http.StatusBadRequest, "%s", "failure")
		return
	}
	message := ctx.PostForm("message")
	go func(msg string) {
		fmt.Println("上传信息的处理 ", msg)
	}(message)
}
```
&emsp;&emsp;这种方式最简单，但是只适用于中小流量的业务，一旦业务请求的处理内容比较多、流量比较大，程序很快就撑不住了。

2. goroutine之间进行通信使用channel：
```
const MAX_QUEUE = 256

func main() {
	channel := make(chan string, MAX_QUEUE)

	go func(msg string) {
		channel <- msg	//向信道中存消息
	}("ping")

	msg := <- channel	//从信道中去消息
	fmt.Println(msg)
}
```
&emsp;&emsp;第二种方式就是使用channel，加入缓冲队列的内容，每次收到一个请求，将一些工作放入到队列中，每次从队列中拿出工作进行处理：
```
const MAX_QUEUE = 256

var channel chan string

func main() {
	go startProcessor()
	router := gin.Default()
	router.Handle("POST", "/submit", submit)
	router.Run(":8080")
}

func init() {
	channel = make(chan string, MAX_QUEUE)
}

func submit(ctx *gin.Context) {
	if err := ctx.Request.ParseForm(); err != nil {
		ctx.String(http.StatusBadRequest, "%s", "failure")
		return
	}
	message := ctx.PostForm("message")
	channel <- message
	ctx.String(http.StatusOK, "%s", "success")
}

func startProcessor() {
	for {
		select {
		case msg := <-channel:
			fmt.Println("上传信息的处理 ", msg)
		}
	}
}
```

&emsp;&emsp;这种方式适用于请求访问的速率小于等于队列执行的任务速率的情况，如果请求访问的速率远远大于队列执行任务的速率，很快缓冲队列就满了，后续的请求就会阻塞。

3. 使用Job/Worker模式，这种可以认为是go使用channel实现了一个工作线程池，两层的通道系统，一个通道用作任务队列，一个通道用到控制处理任务时的并发量
```
const (
	MAX_QUEUE = 256
	MAX_WORKER = 32
	MAX_WORKER_POOL_SIZE = 5
)

var JobQueue chan string

//用来管理执行管道中的任务
type Worker struct {
	WorkerPool chan chan string
	JobChannel chan string
	quit chan bool
}

func NewWorker(workerPool chan chan string) *Worker {
	return &Worker{
		WorkerPool:workerPool,
		JobChannel:make(chan string),
		quit:	   make(chan bool),
	}
}

//开启当前的worker，循环上传channel中的job；并同时监听quit退出标识位，判断是否关闭该channel
func (w *Worker) Start() {
	go func() {
		for {
			w.WorkerPool <- w.JobChannel
			select {
			case job := <-w.JobChannel:
				fmt.Println(job)
			case <-w.quit://收到停止信号，退出
				return
			}
		}
	}()
}

//关闭该channel，这里是将channel标识位设置为关闭，实际在worker执行中关闭
func (w *Worker) Stop() {
	go func() {
		w.quit <- true
	}()
}

type Dispatcher struct {
	WorkerPool chan chan string
	quit       chan bool
}

func NewDispatcher(maxWorkers int) *Dispatcher {
	pool := make(chan chan string, maxWorkers)
	return &Dispatcher{WorkerPool: pool}
}

func (d *Dispatcher) dispatcher() {
	for {
		select {
		case job := <-JobQueue:
			go func(job string) {
				jobChannel := <-d.WorkerPool
				jobChannel <- job
			}(job)
		case <-d.quit:
			return
		}
	}
}

func (d *Dispatcher) Run() {
	for i := 0; i < MAX_WORKER_POOL_SIZE; i++ {
		worker := NewWorker(d.WorkerPool)
		worker.Start()
	}
	go d.dispatcher()
}

func main() {
	dispatcher := NewDispatcher(MAX_WORKER)//创建任务分派器
	dispatcher.Run()//任务分派器开始工作

	router := gin.Default()
	router.Handle("POST", "/submit", submit)
	router.Run(":8080")
}

func init() {
	JobQueue = make(chan string, MAX_QUEUE)
}

func submit(ctx *gin.Context) {
	if err := ctx.Request.ParseForm(); err != nil {
		ctx.String(http.StatusBadRequest, "%s", "failure")
		return
	}
	message := ctx.PostForm("message")
	JobQueue <- message
	ctx.String(http.StatusOK, "%s", "success")
}
```
