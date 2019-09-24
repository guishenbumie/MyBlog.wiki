1. 基本概念

&emsp;&emsp;值类型：int、float、bool、string等基本数据类型，数组和结构体struct

&emsp;&emsp;引用类型：指针、slice切片、map、管道chan、interface等

&emsp;&emsp;值传递相当于是复制了一份数据，引用传递相当于是复制了指针的地址

&emsp;&emsp;可以把地址和值两个东西看成是一个k-v结构，k就是地址，v就是值。一个int类型的变量a，&a表示取变量a的地址，获得的是k-v结构中的k；一个int指针类型的变量b，*b表示b指针变量指向的地址的值，获得的是k-v结构中的v。

2. 根据代码例子理解

2.1.1 基本类型的值传递

```
func modify(v int) {
	v = 999
	fmt.Println(&v)//0xc00006e020
}

func main() {
	i := 1
	fmt.Println(&i)//0xc00006e008
	modify(i)
	fmt.Println(&i)//0xc00006e008
	fmt.Println(i)//1
}
```
&emsp;&emsp;这是值传递，传入modify方法中的是一个值的拷贝，所以对传递到方法中的变量进行修改不会对原始的变量产生影响。

2.1.2 基本类型的引用传递

```
func modify(v *int) {
        fmt.Println(&v)//0xc00007a020
	fmt.Println(v)//0xc00008e000
	*v = 999
        fmt.Println(&v)//0xc00007a020
	fmt.Println(v)//0xc00008e000
}

func main()  {
	i := 1
	fmt.Println(&i)//0xc00008e000
	modify(&i)
	fmt.Println(&i)//0xc00008e000
	fmt.Println(i)//999
}
```
&emsp;&emsp;这是引用传递，传入modify方法中的是一个指针的拷贝，对指针指向的地址进行修改，原指针指向的就是这个地址，所以原指针的指向的地址的值也被改了。但是有个使用方式，传入时是指针传递，但是使用时不对，也不能修改：
```
func modify(v *int) {
	fmt.Println(&v)//0xc00007a020
	fmt.Println(v)//0xc000070008
	n := 888
	v = &n
	fmt.Println(&v)//0xc00007a020
	fmt.Println(v)//0xc000070020
}

func main()  {
	i := 1
	fmt.Println(&i)//0xc000070008
	modify(&i)
	fmt.Println(&i)//0xc000070008
	fmt.Println(i)//1
}
```
&emsp;&emsp;虽然传入的方法中的是指针，但是在方法中将另一个指针变量赋值给了指针v，覆盖了，而不是对指针指向的地址进行操作，所以方法外的原指针变量没有任何变动。

2.2.1 结构体的值传递

```
type Person struct {
	Age  int
	Name string
}

func (v Person) modify() {
	v.Age = 99
	fmt.Printf("%p\n", &v)//0xc000070020
}

func main() {
	p := Person{
		Age: 1,
	}
	fmt.Printf("%p\n", &p)//0xc000070008
	p.modify()
	fmt.Printf("%p\n", &p)//0xc000070008
	fmt.Println(p)//{1}
}
```
&emsp;&emsp;这也是值传递，所以方法内对变量进行修改原变量不会被修改。

2.2.2 结构体的引用传递

```
type Person struct {
	Age  int
	Name string
}

func (v *Person) modify() {
	v.Name = "haha"
	fmt.Printf("%p\n", &v)//0xc00007a020
        fmt.Printf("%p\n", &(*v))//0xc000084020
	fmt.Println(&v.Name)//0xc000084028
}

func main() {
	p := Person{
		Age:  1,
		Name: "xixi",
	}
	fmt.Printf("%p\n", &p)//0xc000084020
	fmt.Printf("%p\n", &p.Age)//0xc000084020
	fmt.Printf("%p\n", &p.Name)//0xc000084028
	p.modify()
	fmt.Printf("%p\n", &p)//0xc000084020
	fmt.Printf("%p\n", &p.Name)//0xc000084028
	fmt.Println(p)//{1 haha}
}
```
&emsp;&emsp;结构体的指针传递和基本数据类型一样，方法里传的是指针的拷贝，但是指针指向的地址和原指针指向的地址值是一样的。和上面2.2的一样，如果对传到方法的指针变量进行赋值覆盖操作，也是不会影响远指针的，如果需要声明一个新的指针变量替换原指针的值，要么对struct里的每个值一个替换（贼蠢）；要么就将传进方法内的指针变量指向的地址的值进行修改，覆盖成新的值。

2.3.1 切片

```
func modify(v []int) {
	fmt.Printf("%p\n", &v)//0xc00008a060
	fmt.Printf("%p\n", v)//0xc00008c000
	fmt.Printf("%p\n", &v[1])//0xc00008c008
	v[1] = 999
	fmt.Printf("%p\n", &v)//0xc00008a060
	fmt.Printf("%p\n", v)//0xc00008c000
}

func main() {
	i := []int{
		1,
		2,
	}
	fmt.Printf("%p\n", &i)//0xc00008a020
	fmt.Printf("%p\n", i)//0xc00008c000
	fmt.Printf("%p\n", &i[1])//0xc00008c008
	modify(i)
	fmt.Printf("%p\n", &i)//0xc00008a020
	fmt.Printf("%p\n", i)//0xc00008c000
	fmt.Printf("%p\n", &i[1])//0xc00008c008
	fmt.Println(i)//[1 999]
}
```
&emsp;&emsp;切片的数据结构里除了len和cap值外还有一个ptr指针，因此虽然切片不是指针但是却是引用传递；`fmt.Printf("%p\n", &i)`输出的是i变量的本身的地址，`fmt.Printf("%p\n", i)`输出的是i切片的指针的地址，`fmt.Printf("%p\n", &i[1])`输出的是切片中的索引1的变量的地址；切片是引用传递，因此对切片内的元素进行更改，原变量内的元素也会更改。map和管道chan与切片的原理类似都是引用传递，但是数组不是引用传递，数组是值传递，因为数组的数据结构内没有指针。

2.3.2 切片的append

```
func modify(v []int) {
	fmt.Printf("%p\n", &v)//0xc00008c060
	fmt.Printf("%p\n", v)//0xc00008e000
	v = append(v, 3)
	fmt.Printf("%p\n", &v)//0xc00008c060
	fmt.Printf("%p\n", v)//0xc00007c020
}

func main() {
	i := []int{
		1,
		2,
	}
	fmt.Printf("%p\n", &i)//0xc00008c020
	fmt.Printf("%p\n", i)//0xc00008e000
	modify(i)
	fmt.Printf("%p\n", &i)//0xc00008c020
	fmt.Printf("%p\n", i)//0xc00008e000
	fmt.Println(i)//[1 2]
}
```
&emsp;&emsp;切片虽然是引用传递，但是对于append操作是将方法中的切片的指针地址赋值成新的地址，已经不再指向原来的地址了，因此append的操作不会对原切片产生影响。

```
func modify(v *[]int) {
	fmt.Printf("%p\n", &v)//0xc00007a020
	fmt.Printf("%p\n", v)//0xc000084020
	*v = append(*v, 3)
	fmt.Printf("%p\n", &v)//0xc00007a020
	fmt.Printf("%p\n", v)//0xc000084020
}

func main() {
	i := []int{
		1,
		2,
	}
	fmt.Printf("%p\n", &i)//0xc000084020
	fmt.Printf("%p\n", i)//0xc000070010
	modify(&i)
	fmt.Printf("%p\n", &i)//0xc000084020
	fmt.Printf("%p\n", i)//0xc000078020
	fmt.Println(i)//[1 2 3]
}
```
&emsp;&emsp;方法中对切片要进行append操作时，传入i变量的本身的地址，append操作时append的是i指向的地址，i本身的地址没有变化，这样方法外的原变量也修改成功了。