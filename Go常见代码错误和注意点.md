## 常量与变量

```
func main() {
	const (
		a, b = "golang", 100
		d, e
		f bool = true
		g
	)
	fmt.Println(d, e, g)
}
```

输出：

```
golang
100
true
```

在同一个 const group 中，如果常量定义与前一行的定义一致，则可以省略类型和值。编译时，会按照前一行的定义自动补全


```
func main() {
	const N = 100
	var x int = N

	const M int32 = 100
	var y int = M
	fmt.Println(x, y)
}
```

编译失败：cannot use M (type int32) as type int in assignment

Go 语言中，常量分为无类型常量和有类型常量两种，const N = 100，属于无类型常量，赋值给其他变量时，如果字面量能够转换为对应类型的变量，则赋值成功，例如，var x int = N。但是对于有类型的常量 const M int32 = 100，赋值给其他变量时，需要类型匹配才能成功，所以显示地类型转换：

var y int = int(M)


```
func main() {
	var a int8 = -1
	var b int8 = -128 / a
	fmt.Println(b)
}
```

输出：-128

int8 能表示的数字的范围是 [-2^7, 2^7-1]，即 [-128, 127]。-128 是无类型常量，转换为 int8，再除以变量 -1，结果为 128，常量除以变量，结果是一个变量。变量转换时允许溢出，符号位变为1，转为补码后恰好等于 -128。

对于有符号整型，最高位是是符号位，计算机用补码表示负数。补码 = 原码取反加一。


```
func main() {
	const a int8 = -1
	var b int8 = -128 / a
	fmt.Println(b)
}
```

编译失败：constant 128 overflows int8

-128 和 a 都是常量，在编译时求值，-128 / a = 128，两个常量相除，结果也是一个常量，常量类型转换时不允许溢出，因而编译失败。

## defer

defer使用栈，先进后出

```
package main
import("fmt") 
func main() {
    defer_call()
}
func defer_call() {
    defer func() {
        fmt.Print("打印前")
    }()
    defer func() {
        fmt.Print("打印中")
    }() 
    defer func() {
        fmt.Print("打印后")
    }() 
    panic("触发异常")
}

//输出：打印后打印中打印前panic: 触发异常
```

下面代码输出什么

```
func calc(index string, a, b int) int {
    ret := a + b 
    fmt.Println(index, a, b, ret) 
    return ret
}
func main() {
    a := 1
    b := 2 
    defer calc("1", a, calc("10", a, b))
    a = 0 
    defer calc("2", a, calc("20", a, b)) 
    b = 1
}
```

输出

```
10 1 2 3
20 0 2 2
2 0 2 2
1 1 3 4
```

这道题类似第1题需要注意到defer执行顺序和值传递 index:1肯定是最后执行的，但是index:1的第三个参数是一个函数，所以最先被调用calc("10",1,2)==>10,1,2,3 执行index:2时,与之前一样，需要先调用calc("20",0,2)==>20,0,2,2 执行到b=1时候开始调用，index:2==>calc("2",0,2)==>2,0,2,2 最后执行index:1==>calc("1",1,3)==>1,1,3,4


```
type T struct{}

func (t T) f(n int) T {
	fmt.Print(n)
	return t
}

func main() {
	var t T
	defer t.f(1).f(2)
	fmt.Print(3)
}
```

输出：132

defer 延迟调用时，需要保存函数指针和参数，因此链式调用的情况下，除了最后一个函数/方法外的函数/方法都会在调用时直接执行。也就是说 t.f(1) 直接执行，然后执行 fmt.Print(3)，最后函数返回时再执行 .f(2)，因此输出是 132。

```
func main() {
	n := 1
	defer func() {
		fmt.Println(n)
	}()
	n += 100
}
```

输出：101

匿名函数没有通过传参的方式将 n 传入，因此匿名函数内的 n 和函数外部的 n 是同一个，延迟执行时，已经被改变为 101。


```
func main() {
	n := 1
	if n == 1 {
		defer fmt.Println(n)
		n += 100
	}
	fmt.Println(n)
}
```

输出：

```
101
1
```

先打印 101，再打印 1。defer 的作用域是函数，而不是代码块，因此 if 语句退出时，defer 不会执行，而是等 101 打印后，整个函数返回时，才会执行。

## foreach

以下代码有什么问题

```
type student struct {
    Name string 
    Age int
}
func pase_student() {
    m := make(map[string] * student)
    stus := [] student {
        {
            Name: "zhou",
            Age: 24,
        }, {
            Name: "li",
            Age: 23,
        }, {
            Name: "wang",
            Age: 22,
        },
    }
    for _, stu := range stus {
        m[stu.Name] = &stu
    }
}
```

m中的name都是wang，因为foreach的stu每次都是指向那一个副本的地址，然后加到map中后，最后一次stu的那么是wang，map前两个key的value的也是指向此时的stu的地址，所以也变成的wang

```
//可以改成
for i := 0; i < len(stus); i++ {
    m[stus[i].Name] = & stus[i]
}
//或者
for _, stu := range stus {
    ss := stu
    m[stu.Name] = &ss
}
```

## go执行的随机性和闭包

下面的代码会输出什么

```
func main() {
    runtime.GOMAXPROCS(1)
    wg := sync.WaitGroup {}
    wg.Add(20)
    for i := 0; i < 10; i++ {
        go func() {
            fmt.Println("A: ", i) 
            wg.Done()
        }()
    }
    for i := 0; i < 10; i++ {
        go func(i int) {
            fmt.Println("B: ", i)
            wg.Done()
        }(i)
    }
    wg.Wait()
}
```

不知道输出什么，只能说是随机数字。但是A:均为输出10，B:从0~9输出(顺序不定)。

第一个go func中i是外部for的一个变量，地址不变化。遍历完成后，最终i=10。故go func执行时，i的值始终是10。

第二个go func中i是函数参数，与外部for中的i完全是两个变量。尾部(i)将发生值拷贝，go func内部指向值拷贝地址。

## go的组合继承

下面代码会输出什么

```
type People struct {}
func(p * People) ShowA() {
    fmt.Println("showA")
    p.ShowB()
}
func(p * People) ShowB() {
    fmt.Println("showB")
}
type Teacher struct {
    People
}
func(t * Teacher) ShowB() {
    fmt.Println("teacher showB")
}
func main() {
    t := Teacher {}
    t.ShowA()
}
```

输出：
```
showA
showB
```

这是Golang的组合模式，可以实现OOP的继承。被组合的类型People所包含的方法虽然升级成了外部类型Teacher这个组合类型的方法（一定要是匿名字段），但它们的方法(ShowA())调用时接受者并没有发生变化。此时People类型并不知道自己会被什么类型组合，当然也就无法调用方法时去使用未知的组合者Teacher类型的功能。

## select的随机性

下面代码会触发异常吗

```
func main() {
    runtime.GOMAXPROCS(1) 
    int_chan := make(chan int, 1) 
    string_chan := make(chan string, 1) 
    int_chan <- 1 
    string_chan <- "hello"
    select {
        case value := <-int_chan:
            fmt.Println(value)
        case value := <-string_chan:
            panic(value)
    }
}
```

select会随机选择一个可用channel做收发操作。所以代码是有可能触发异常，也有可能不会。

有三点原则：

select 中只要有一个case能return，则立刻执行。 *

当如果同一时间有多个case均能return则伪随机方式抽取任意一个执行。

如果没有一个case能return则可以执行”default”块。

## lock

下面的代码有什么问题

```
type UserAges struct {
    ages map[string]
    int sync.Mutex
}
func(ua * UserAges) Add(name string, age int) {
    ua.Lock()
    defer ua.Unlock()
    ua.ages[name] = age
}
func(ua * UserAges) Get(name string) int {
    if age, ok := ua.ages[name]; ok {
        return age
    }
    return -1
}
```

map线程安全，可能会出现fatal error: concurrent map read and map write

改为

```
func(ua * UserAges) Get(name string) int {
    ua.Lock() 
    defer ua.Unlock() 
    if age, ok := ua.ages[name]; ok {
        return age
    }
    return -1
}
```

## interface内部结构

以下代码打印出来什么内容

```
package main
import(
    "fmt"
) 
type People interface {
    Show()
}
type Student struct {}
func(stu * Student) Show() {}
func live() People {
    var stu * Student
    return stu
}
func main() {
    if live() == nil {
        fmt.Println("AAAAAAA")
    } else {
        fmt.Println("BBBBBBB")
    }
}
```

输出：

```
BBBBBBB
```

go中的接口分为两种一种是空的接口类似这样:

```
var in interface{}
```

另一种如题目：

```
type People interface {
    Show()
}
```

他们的底层结构如下：

```
type eface struct {      
    //空接口   
    _type *_type         //类型信息    
    data  unsafe.Pointer //指向数据的指针(go语言中特殊的指针类型unsafe.Pointer类似于c语言中的void*)
}
type iface struct {      
    //带有方法的接口    
    tab  *itab           //存储type信息还有结构实现方法的集合    
    data unsafe.Pointer  //指向数据的指针(go语言中特殊的指针类型unsafe.Pointer类似于c语言中的void*)}
type _type struct {   
    size       uintptr  //类型大小    
    ptrdata    uintptr  //前缀持有所有指针的内存大小    
    hash       uint32   //数据hash值    
    tflag      tflag    align      uint8    //对齐    
    fieldalign uint8    //嵌入结构体时的对齐    
    kind       uint8    //kind 有些枚举值kind等于0是无效的    
    alg        *typeAlg //函数指针数组，类型实现的所有方法    
    gcdata    *byte    str       nameOff    ptrToThis typeOff
}
type itab struct {    
    inter  *interfacetype  //接口类型   
    _type  *_type          //结构类型    
    link   *itab    bad    int32    inhash int32    fun    [1]uintptr      //可变大小 方法集合
}
```

可以看出iface比eface 中间多了一层itab结构。 itab 存储_type信息和[]fun方法集，从上面的结构我们就可得出，因为data指向了nil 并不代表interface 是nil，所以返回值并不为空。