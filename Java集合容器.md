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

1.1 List：一个有序（元素存入集合的顺序和取出的顺序一致）容器，元素可以重复，可以插入多个null元素，元素都有索引。

* ArrayList：

1.2 Set：一个无序（存入和取出顺序有可能不一致）容器，不可以存储重复元素，只允许存入一个null元素，必须保证元素唯一性。
2.1 Map：一个键值对集合，存储键、值和之间的映射。 Key无序，唯一；value 不要求有序，允许重复。