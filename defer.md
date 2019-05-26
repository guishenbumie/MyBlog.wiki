go中有一个defer语句，这个语句相对于C、C++、java来说比较特殊。
defer语句表示延期执行，用来调度一个函数调用，使其在执行defer的函数即将返回之前才被执行，典型的使用场景是对于锁的释放或者关闭文件，可以防止写函数的过程中写到后面忘记释放锁或者关闭文件。
defer语句，它的参数是在defer执行的时候被求值，而不是在调用的时候被求值，这样除了不用担心参数在执行的过程中被改变，还意味着一个单个被延期执行的的调用点可以延期多个函数执行
例如：
for i := 0; i < 5; i++ {
    defer fmt.Printf("%d ", i)
}
输出：4 3 2 1 0
还例如：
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
输出：
entering: b
in b
entering: a
in a
leaving: a
leaving: b


