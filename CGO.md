CGO用于在GO代码中使用C语言编程，或者说是调用C代码封装的链接库文件中编写的函数，有些想用的东西GOLANG没有官方源码，但是C语言有时，就可以用CGO调用它。

```
////#include <stdio.h>
//import "C"
//
//func main() {
//	C.puts(C.CString("hello world"))
//}

/*
#include <stdio.h>

static void SayHello(const char* s) {
    puts(s);
}
*/
import "C"

func main() {
	C.SayHello(C.CString("Hello, World"))
}
```

[CGO快速入门](https://chai2010.cn/advanced-go-programming-book/ch2-cgo/ch2-01-hello-cgo.html)