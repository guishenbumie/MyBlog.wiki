## 面向对象三大特性

### 封装

隐藏对象的属性和实现细节，仅对外提供公共访问方式，将变化隔离，便于使用，提高复用性和安全性。

### 继承

继承是使用已存在的类的定义作为基础建立新类的技术，新类的定义可以增加新的数据或新的功能，也可以用父类的功能，但不能选择性地继承父类。通过使用继承可以提高代码复用性。继承是多态的前提。

1. 子类拥有父类非 private 的属性和方法。
2. 子类可以拥有自己属性和方法，即子类可以对父类进行扩展。
3. 子类可以用自己的方式实现父类的方法。

### 多态

父类或接口定义的引用变量可以指向子类或具体实现类的实例对象。提高了程序的拓展性。在Java中有两种形式可以实现多态：继承（多个子类对同一方法的重写）和接口（实现接口并覆盖接口中同一方法）。

## 类和接口

### 抽象类和接口

```
              抽象类                                  接口
1. 声明       使用abstract关键字声明                   使用interface关键字声明
2. 实现       子类使用extends关键字来继承抽象类          子类使用implements关键字来实现接口
3. 构造器      可以有构造器                            没有
4. 访问修饰符  可以是任意访问修饰符                      默认修饰符是public。并且不允许定义为 private 或者 protected
5. 多继承     一个类最多只能继承一个抽象类                一个类可以实现多个接口
6. 字段声明    可以是任意的                            默认都是 static 和 final 的
```

### 抽象类和普通类区别

1. 抽象类可以包含抽象方法，普通类不能包含抽象方法。
2. 抽象类不能直接实例化，普通类可以直接实例化。

### 抽象类能使用 final 修饰吗

不能，定义抽象类就是让其他类继承的，如果定义为 final 该类就不能被继承，这样彼此就会产生矛盾，所以 final 不能修饰抽象类

### 内部类

在Java中，可以将一个类的定义放在另外一个类的定义内部，这就是内部类。内部类本身就是类的一个属性，与其他属性定义方式一致。

1. 一个内部类对象可以访问创建它的外部类对象的内容，包括私有数据！
2. 内部类不为同一包的其他类所见，具有很好的封装性；
3. 内部类有效实现了“多重继承”，优化 java 单继承的缺陷。
4. 匿名内部类可以很方便的定义回调。

### 内部类分类

1. 静态内部类：定义在类内部的静态类；静态内部类可以访问外部类所有的静态变量，而不可访问外部类的非静态变量；静态内部类的创建方式，new 外部类.静态内部类()
```
public class Outer {
    private static int radius = 1;
    static class StaticInner {
        public void visit() {
            System.out.println("visit outer static  variable:" + radius);
        }
    }
}

Outer.StaticInner inner = new Outer.StaticInner();
inner.visit();
```

2. 成员内部类：定义在类内部，成员位置上的非静态类；成员内部类可以访问外部类所有的变量和方法，包括静态和非静态，私有和公有。成员内部类依赖于外部类的实例，它的创建方式外部类实例.new 内部类()
```
public class Outer {
    private static  int radius = 1;
    private int count =2;
    class Inner {
        public void visit() {
            System.out.println("visit outer static  variable:" + radius);
            System.out.println("visit outer   variable:" + count);
        }
    }
}

Outer outer = new Outer();
Outer.Inner inner = outer.new Inner();
inner.visit();
```

3. 局部内部类：定义在方法中的内部类；定义在实例方法中的局部类可以访问外部类的所有变量和方法，定义在静态方法中的局部类只能访问外部类的静态变量和方法。局部内部类的创建方式，在对应方法内，new 内部类()
```
public class Outer {
    private  int out_a = 1;
    private static int STATIC_b = 2;
    public void testFunctionClass(){
        int inner_c =3;
        class Inner {
            private void fun(){
                System.out.println(out_a);
                System.out.println(STATIC_b);
                System.out.println(inner_c);
            }
        }
        Inner  inner = new Inner();
        inner.fun();
    }
    public static void testStaticFunctionClass(){
        int d =3;
        class Inner {
            private void fun(){
                // System.out.println(out_a); 编译错误，定义在静态方法中的局部类不可以访问外部类的实例变量
                System.out.println(STATIC_b);
                System.out.println(d);
            }
        }
        Inner  inner = new Inner();
        inner.fun();
    }
}

public static void testStaticFunctionClass(){
    class Inner {
    }
    Inner  inner = new Inner();
 }
```

4. 匿名内部类：匿名内部类就是没有名字的内部类，日常开发中使用的比较多
```
public class Outer {
    private void test(final int i) {
        new Service() {
            public void method() {
                for (int j = 0; j < i; j++) {
                    System.out.println("匿名内部类" );
                }
            }
        }.method();
    }
 }
 //匿名内部类必须继承或实现一个已有的接口 
 interface Service{
    void method();
}
```

### 匿名内部类特点

1. 匿名内部类必须继承一个抽象类或者实现一个接口。
2. 匿名内部类不能定义任何静态成员和静态方法。
3. 当所在的方法的形参需要被匿名内部类使用时，必须声明为 final。
4. 匿名内部类不能是抽象的，它必须要实现继承的类或者实现的接口的所有抽象方法。

## 变量与方法

### 成员变量和局部变量

```
           成员变量                                            局部变量
1. 定义     方法外部，类内部定义的变量                             类的方法中的变量
2. 作用域   针对整个类有效                                       只在某个范围内有效。(一般指的就是方法,语句体内)
3. 存储位置  存储在堆内存中                                       存储在栈内存中
4. 生命周期  随着对象的创建而存在，随着对象的消失而消失               在方法被调用，或者语句被执行的时候存在，当方法调用完，或者语句结束后，就自动释放
5. 初始值   有默认初始值                                         没有默认初始值，使用前必须赋值
```

### 静态变量和实例变量

静态变量： 静态变量由于不属于任何实例对象，属于类的，所以在内存中只会有一份，在类的加载过程中，JVM只为静态变量分配一次内存空间。

实例变量： 每次创建对象，都会为每个对象分配成员变量内存空间，实例变量是属于实例对象的，在内存中，创建几次对象，就有几份成员变量。

### 静态方法和实例方法

在外部调用静态方法时，可以使用"类名.方法名"的方式，也可以使用"对象名.方法名"的方式。而实例方法只有后面这种方式。也就是说，调用静态方法可以无需创建对象。

静态方法在访问本类的成员时，只允许访问静态成员（即静态成员变量和静态方法），而不允许访问实例成员变量和实例方法；实例方法则无此限制。

## 重写（Override）和重载（Overload）

### 构造器是否可被重写

构造器不能被继承，因此不能被重写，但可以被重载

### 重载和重写的区别

方法的重载和重写都是实现多态的方式，区别在于前者实现的是编译时的多态性，而后者实现的是运行时的多态性。

重载：发生在同一个类中，方法名相同参数列表不同（参数类型不同、个数不同、顺序不同），与方法返回值和访问修饰符无关，即重载的方法不能根据返回类型进行区分

重写：发生在父子类中，方法名、参数列表必须相同，返回值小于等于父类，抛出的异常小于等于父类，访问修饰符大于等于父类（里氏代换原则）；如果父类方法访问修饰符为private则子类中就不是重写。

## == 和 equals 的区别

== : 它的作用是判断两个对象的地址是不是相等。即，判断两个对象是不是同一个对象。(基本数据类型 == 比较的是值，引用数据类型 == 比较的是内存地址)

equals() : 它的作用也是判断两个对象是否相等。但它一般有两种使用情况：

情况1：类没有覆盖 equals() 方法。则通过 equals() 比较该类的两个对象时，等价于通过“==”比较这两个对象。

情况2：类覆盖了 equals() 方法。一般，我们都覆盖 equals() 方法来两个对象的内容相等；若它们的内容相等，则返回 true (即，认为这两个对象相等)。

