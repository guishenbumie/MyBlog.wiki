# 常见集合类

```
                               Collection
                 /                 |               \
            Set                   List                Queue
          /    \             /      |      \            |         \
    HashSet  SortedSet ArrayList LinkedList Vector BlockingQueue Deque 
      /          \
LinkedHashSet  NavigableSet
                   \
                 TreeSet


                                 Map
                /        /        ｜       \        \
        HashTable  HashMap IdentityHashMap SortedMap WeakHashMap
                      |                       |
                 LinkedHashMap            NavigableMap
```

# List

List：一个有序（元素存入集合的顺序和取出的顺序一致）容器，元素可以重复，可以插入多个null元素，元素都有索引。

## ArrayList

底层是Object数组，实现了 RandomAccess 接口，是一种随机访问模式。

比较适合顺序添加、随机访问的场景。

删除和插入都需要很多元素的复制，如果元素比较多，会比较损耗性能。

不是线程安全的

动态扩容默认增加50%。

### 底层数组加上了transient修饰



## Vector

Object数组；比arraylist多了个同步化机制（线程安全），使用了 Synchronized 来实现线程同步，效率较低。

动态扩容默认增加1倍。

## LinkedList

双向循环链表，比ArrayList更占内存，除了存储数据，还存储了两个引用，一个指向前一个元素，一个指向后一个元素。

删除和插入快。

没有实现 RandomAccess 接口，表示不支持随机访问。

不是线程安全的。

## 数组和list的转换

数组转 List：使用 Arrays. asList(array) 进行转换。

List 转数组：使用 List 自带的 toArray() 方法。

## 多线程场景下使用list

可以使用Collections 的 synchronizedList 方法将其转换成线程安全的容器后再使用：

```
List<String> synchronizedList = Collections.synchronizedList(list);
synchronizedList.add("aaa");
synchronizedList.add("bbb");

for (int i = 0; i < synchronizedList.size(); i++) {
    System.out.println(synchronizedList.get(i));
}
```

## Iterator迭代器

Iterator 接口提供遍历任何 Collection 的接口。我们可以从一个 Collection 中使用迭代器方法来获取迭代器实例。迭代器取代了 Java 集合框架中的 Enumeration，迭代器允许调用者在迭代过程中移除元素。（Enumeration是线程安全的）。Iterator 的特点是只能单向遍历，但是更加安全，因为它可以确保，在当前遍历的集合元素被更改的时候，就会抛出 ConcurrentModificationException 异常。

```
List<String> list = new ArrayList<>();
Iterator<String> it = list.iterator();
while(it.hasNext()){
  String obj = it.next();
  System.out.println(obj);
}
```

**如何边遍历边移除 Collection 中的元素？**

```
//边遍历边修改 Collection 的唯一正确方式是使用 Iterator.remove() 方法
Iterator<Integer> it = list.iterator();
while(it.hasNext()){
    it.remove();
}
```

## 遍历list

可通过for循环遍历、迭代器、foreach遍历三种方式。

Collections 框架中提供了一个 RandomAccess 接口，用来标记 List 实现是否支持 Random Access。
> 如果一个数据集合实现了该接口，就意味着它支持 Random Access，按位置读取元素的平均时间复杂度为 O(1)，如ArrayList。
> 
> 如果没有实现该接口，表示不支持 Random Access，如LinkedList。

推荐的做法就是，支持 Random Access 的列表可用 for 循环遍历，否则建议用 Iterator 或 foreach 遍历。

# Set

Set：一个无序（存入和取出顺序有可能不一致）容器，不可以存储重复元素，只允许存入一个null元素，必须保证元素唯一性。

set不能循环只能用迭代，因为他无序，无法用下标来取得想要的值。

检索元素效率低下，删除和插入效率高，插入和删除不会引起元素位置改变。

## HashSet

无序，唯一；基于 HashMap 实现的，底层采用 HashMap 来保存元素。

HashSet的值存放于HashMap的key上，HashMap的value统一为PRESENT，因此 HashSet 的实现比较简单，相关 HashSet 的操作，基本上都是直接调用底层 HashMap 的相关方法来完成，HashSet 不允许重复的值。

向HashSet 中add ()元素时，判断元素是否存在的依据，不仅要比较hash值，同时还要结合equles 方法比较。HashSet 中的add ()方法会使用HashMap 的put()方法。（HashMap 比较key是否相等是先比较hashcode 再比较equals ）

```
private static final Object PRESENT = new Object();
private transient HashMap<E,Object> map;

public HashSet() {
    map = new HashMap<>();
}

public boolean add(E e) {
    // 调用HashMap的put方法,PRESENT是一个至始至终都相同的虚值
	return map.put(e, PRESENT)==null;
}
```

## LinkedHashSet

LinkedHashSet 继承自 HashSet，并且其内部是通过 LinkedHashMap 来实现的。

## TreeSet

有序，唯一；红黑树(自平衡的排序二叉树。)


## Iterator

Iterator 接口提供遍历任何 Collection 的接口。我们可以从一个 Collection 中使用迭代器方法来获取迭代器实例。Iterator 的特点是只能单向遍历，但是更加安全，因为它可以确保，在当前遍历的集合元素被更改的时候，就会抛出 ConcurrentModificationException 异常。

```
List<String> list = new ArrayList<>();
Iterator<String> it = list.iterator();
while(it.hasNext()){
  String obj = it.next();
  System.out.println(obj);
}
```

### 如何边遍历边移除 Collection 中的元素

边遍历边修改 Collection 的唯一正确方式是使用 Iterator.remove() 方法：

```
Iterator<Integer> it = list.iterator();
while(it.hasNext()){
   *// do something*
   it.remove();
}
```

下面是常见错误，会报 ConcurrentModificationException 异常：

```
for(Integer i : list){
   list.remove(i)
}
```

# Map

Map：一个键值对集合，存储键、值和之间的映射。 Key无序，唯一；value 不要求有序，允许重复。

## HashMap

JDK1.8之前HashMap由数组+链表组成的，数组是HashMap的主体，链表则是主要为了解决哈希冲突而存在的（“拉链法”解决冲突）.JDK1.8以后在解决哈希冲突时有了较大的变化，当链表长度大于阈值（默认为8）时，将链表转化为红黑树，以减少搜索时间

## LinkedHashMap

LinkedHashMap 继承自 HashMap，所以它的底层仍然是基于拉链式散列结构即由数组和链表或红黑树组成。另外，LinkedHashMap 在上面结构的基础上，增加了一条双向链表，使得上面的结构可以保持键值对的插入顺序。同时通过对链表进行相应的操作，实现了访问顺序相关逻辑。

## HashTable

hashmap多了个线程安全

## TreeMap

红黑树（自平衡的排序二叉树）

# fail-fast

是java集合的一种错误检测机制，当多个线程对集合进行结构上的改变的操作时，有可能会产生 fail-fast 机制。

例如：假设存在两个线程（线程1、线程2），线程1通过Iterator在遍历集合A中的元素，在某个时候线程2修改了集合A的结构（是结构上面的修改，而不是简单的修改集合元素的内容），那么这个时候程序就会抛出 ConcurrentModificationException 异常，从而产生fail-fast机制。

原因：迭代器在遍历时直接访问集合中的内容，并且在遍历过程中使用一个 modCount 变量。集合在被遍历期间如果内容发生变化，就会改变modCount的值。每当迭代器使用hashNext()/next()遍历下一个元素之前，都会检测modCount变量是否为expectedmodCount值，是的话就返回遍历；否则抛出异常，终止遍历。

解决办法：

在遍历过程中，所有涉及到改变modCount值得地方全部加上synchronized。

使用CopyOnWriteArrayList来替换ArrayList



