1. defer

&emsp;&emsp;go中有一个defer语句，这个语句相对于C、C++、java来说比较特殊。

&emsp;&emsp;defer语句表示延期执行，用来调度一个函数调用，使其在执行defer的函数即将返回之前才被执行，典型的使用场景是对于锁的释放或者关闭文件，可以防止写函数的过程中写到后面忘记释放锁或者关闭文件。

&emsp;&emsp;defer语句，它的参数是在defer执行的时候被求值，而不是在调用的时候被求值，这样除了不用担心参数在执行的过程中被改变，还意味着一个单个被延期执行的的调用点可以延期多个函数执行

例如：
```
for i := 0; i < 5; i++ {
    defer fmt.Printf("%d ", i)
}
```
输出：`4 3 2 1 0`

还例如：
```
i := 1
defer fmt.Printf("a %v\n", i)

i++

defer func() {
	fmt.Printf("b %v\n", i)
}()

i++

fmt.Printf("c %v\n", i)
```
输出：
```
c 3
b 3
a 1
```

还例如：
```
func trace(s string) string {
    fmt.Println("entering:", s)
    return s
}

func un(s string) {
    fmt.Println("leaving:", s)
}

func a() {
    defer un(trace("a"))
    fmt.Println("in a")
}

func b() {
    defer un(trace("b"))
    fmt.Println("in b")
    a()
}

func main() {
    b()
}
```
输出：
```
entering: b
in b
entering: a
in a
leaving: a
leaving: b
```

2. new

&emsp;&emsp;new，这是一个用来分配内存的内建函数，但是不像在其它语言中，它并不初始化内存，只是将其置零，有时候零值并不够好，需要一个初始化构造器。
```
func NewFile(fd int, name string) *File {
    if fd < 0 {
        return nil
    }
    f := new(File)
    f.fd = fd
    f.name = name
    f.dirinfo = nil
    f.nepipe = 0
    return f
}
```
或者
```
func NewFile(fd int, name string) *File {
    if fd < 0 {
        return nil
    }
    return &File{fd, name, nil, 0}
}
```

3. make

&emsp;&emsp;内建函数make(T,args)与new(T)的用途不一样。它只用来创建slice，map和channel，并且返回一个初始化的(而不是置零)，类型为T的值（而不是*T）。之所以有所不同，是因为这三个类型的背后是象征着，对使用前必须初始化的数据结构的引用。

4. 类型断言
&emsp;&emsp;类型断言接受一个接口值，从中抽取出显式指定类型的值：
```
var value interface{}
str := value.(string)
```
&emsp;&emsp;不过，如果该值不包含一个字符串，则程序会产生一个运行时错误。为了避免这样，可以使用“comma, ok”的习惯用法来安全地测试值是否为一个字符串：
```
str, ok := value.(string)
if ok {
    fmt.Printf("string value is: %q\n", str)
} else {
    fmt.Printf("value is not a string\n")
}
```