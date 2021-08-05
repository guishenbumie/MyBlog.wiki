闭包：可以使用另外一个函数作用域中的变量的函数。

&emsp;&emsp;Go语言里有函数类型的变量，虽然不能在一个函数里直接声明另一个函数，但是可以在一个函数中声明一个匿名函数类型的的变量，此时这个匿名函数类型成为闭包。闭包，就是有函数和其相关的引用环境组合而成的实体。闭包的特点，内函数对外函数的变量的修改，是对变量的引用，且变量被引用后，它所在的函数结束，这个变量也不会马上被销毁。

```
func main() {
	c1 := f1(0)
	c2 := f1(0)
	fmt.Println(c1())//1
	fmt.Println(c2())//1
	fmt.Println(c1())//2

	c3 := f2(10)
	c4 := f2(20)
	fmt.Println(c3())//11
	fmt.Println(c4())//21
	fmt.Println(c3())//11
}

func f1(i int) func() int {
	return func() int {
		i++
		return i
	}
}

func f2(i int) func() int {
	sum := i
	return func() int {
		return sum + 1
	}
}
```