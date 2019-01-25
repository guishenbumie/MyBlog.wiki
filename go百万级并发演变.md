1. go语言最大的优势在于能够支持百万级高并发，最关键的在于go使用了比线程更轻量级的类似与协程的goroutine，每一个goroutine初始分配的栈空间只有2k，开启一个goroutine方式很简单，
```
        go func(s string) {
		fmt.Println(s)
	}("hello world!")
```
关键字go后面加上方法。

2. 
