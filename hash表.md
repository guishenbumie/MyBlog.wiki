Hash函数就是将任意长度的输入转化成固定长度的输出的一类函数。

因为数组对随机插入和删除支持不好，链表对随机访问支持不好，hash应运而生，搜索、插入、删除都是O(1)；但在最差情况下，会退化成O(n)。

hash表是基于数组+链表的实现的。数组在内存中是一块连续的空间，只要知道查找数据的下标就可快速定位到数据的内存地址，即数组查找数据的时间复杂度为O(1)。hash表的存储结构是<key，value>的形式，数据读取时，只需提供key就可快速查找到value。hash表依据数组利用下标快读查找数据的特性来实现这样的查找方式的。

哈希冲突时，有两种解决方法：链地址法和开放地址法（链地址法用的最多，反正java的hashmap是用的这个）

https://mp.weixin.qq.com/s?__biz=MzU1MDE4MzUxNA==&mid=2247483671&idx=1&sn=f3455ad3c605798fce3ee787b15674f0&chksm=fba53622ccd2bf34c346a43cdce7915ebc845f0ce7a923b3b5e23c20d53282065057a134a3b5&scene=21#wechat_redirect

https://mp.weixin.qq.com/s?__biz=MzU1MDE4MzUxNA==&mid=2247483679&idx=1&sn=4a51847fb40fafe418bca0b906a03e0a&chksm=fba5362accd2bf3cba68324072863e93a354e65ecb1bdfb9f7dbd857af41f553b72d46b2cb36&scene=21#wechat_redirect

https://mp.weixin.qq.com/s?__biz=MzU1MDE4MzUxNA==&mid=2247484577&idx=1&sn=dd21ea50b46935a7763d1d4682f0e40f&scene=21#wechat_redirect

java hashmap的超级简单的讲解https://mp.weixin.qq.com/s?__biz=MzU1MDE4MzUxNA==&mid=2247484128&idx=1&sn=f26f61378a9677c120e0d4a36f8d6e01&chksm=fba535d5ccd2bcc35b4f92a5e1bfe282845e7220ba99d3833e5b9dc05397ea6f81e88e6c7507&scene=21#wechat_redirect