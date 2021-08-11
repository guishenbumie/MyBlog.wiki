Hash函数就是将任意长度的输入转化成固定长度的输出的一类函数。

因为数组对随机插入和删除支持不好，链表对随机访问支持不好，hash应运而生，搜索、插入、删除都是O(1)；但在最差情况下，会退化成O(n)。

hash表是基于数组+链表的实现的。数组在内存中是一块连续的空间，只要知道查找数据的下标就可快速定位到数据的内存地址，即数组查找数据的时间复杂度为O(1)。hash表的存储结构是<key，value>的形式，数据读取时，只需提供key就可快速查找到value。hash表依据数组利用下标快读查找数据的特性来实现这样的查找方式的。

哈希冲突时，有两种解决方法：链地址法和开放地址法（链地址法用的最多，反正java的hashmap是用的这个）

https://mp.weixin.qq.com/s?__biz=MzU1MDE4MzUxNA==&mid=2247483671&idx=1&sn=f3455ad3c605798fce3ee787b15674f0&chksm=fba53622ccd2bf34c346a43cdce7915ebc845f0ce7a923b3b5e23c20d53282065057a134a3b5&scene=21#wechat_redirect

https://mp.weixin.qq.com/s?__biz=MzU1MDE4MzUxNA==&mid=2247483679&idx=1&sn=4a51847fb40fafe418bca0b906a03e0a&chksm=fba5362accd2bf3cba68324072863e93a354e65ecb1bdfb9f7dbd857af41f553b72d46b2cb36&scene=21#wechat_redirect

https://mp.weixin.qq.com/s?__biz=MzU1MDE4MzUxNA==&mid=2247484577&idx=1&sn=dd21ea50b46935a7763d1d4682f0e40f&scene=21#wechat_redirect

java hashmap的超级简单的讲解https://mp.weixin.qq.com/s?__biz=MzU1MDE4MzUxNA==&mid=2247484128&idx=1&sn=f26f61378a9677c120e0d4a36f8d6e01&chksm=fba535d5ccd2bcc35b4f92a5e1bfe282845e7220ba99d3833e5b9dc05397ea6f81e88e6c7507&scene=21#wechat_redirect

分布式系统中常用到hash算法，但是使用的是一致性hash算法，传统的哈希表中，添加或删除一个槽位的几乎需要对所有关键字进行重新映射；在使用一致哈希算法后，哈希表槽位数（大小）的改变平均只需要对 K/n 个关键字重新映射，其中K是关键字的数量，n是槽位数量。

一致哈希将每个对象映射到圆环边上的一个点，系统再将可用的节点机器映射到圆环的不同位置。查找某个对象对应的机器时，需要用一致哈希算法计算得到对象对应圆环边上位置，沿着圆环边上查找直到遇到某个节点机器，这台机器即为对象应该保存的位置。 当删除一台节点机器时，这台机器上保存的所有对象都要移动到下一台机器。添加一台机器到圆环边上某个点时，这个点的下一台机器需要将这个节点前对应的对象移动到新机器上。 更改对象在节点机器上的分布可以通过调整节点机器的位置来实现。

https://crossoverjie.top/2018/01/08/Consistent-Hash/

https://segmentfault.com/a/1190000021199728

一致性hash和redis hash槽的区别

1. redis hash槽并不是闭合的，它一共有16384个槽，使用CRC16算法计算key的hash值，与16384取模，确定数据在哪个槽中，从而找到所属的redis节点；一致性hash表示一个0到2^32的圆环，对数据计算hash后落到该圆环中，顺时针第一个节点为其所属服务。

2.一致性hash是通过虚拟节点去避免服务节点宕机后数据转移造成的服务访问量激增、内存占用率过高、数据倾斜等问题，保证数据完整性和集群可用性的；而hash集群是使用主从节点的形式，主节点提供读写服务，从节点进行数据同步备份，当主节点出现故障后，从节点继续提供服务