## defer执行顺序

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

## 

