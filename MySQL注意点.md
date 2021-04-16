1. 不要使用负向查询（not in,<>,not like等），如果sql中只有这类条件，会导致全表扫描。

2. 不要使用%开头的模糊查询，会导致查询无法使用索引，全表扫描。

3. 不要在WHERE条件的字段上直接使用函数或者表达式，比如：

`select name from users where for_unixtime(register_day) >= '2019-08-08'`

这种方式会导致全表扫描。改成这样的写法：

`select name from users where register_day >= unix_timestamp('2019-08-08')`

4. 不要再WHERE条件的字段上使用隐式转换，比如users表中的phone字段是varchar类型，并且对phone建立了索引，使用下面的写法：

`select name from users where phone = 123456789`

这里会触发隐式转换成，将phone从varchar转换成数字类型，这样会导致无法使用索引，全表扫描。应该改成：

`select name from users where phone = '123456789'`

5. 避免使用select *，获取不必要的列会增加无谓的cpu、io、net等消耗，如果有覆盖索引情况下会导致无法有效的利用覆盖索引，开发阶段容易忘记添加或删除了字段，出bug。

6. 使用分片库的情况下，查询不带分片健容易引起查询放大的问题，会造成所有分片做无效查询。

7. 不要在主库上执行统计sql，如count、sum等。

8. 不要对大表使用join、子查询。

9. 不要对超过3个表使用join查询。

10. 主键推荐使用自增ID，不要使用UUID。因为在InnoDB存储引擎中，主键索引是作为聚簇索引存在的，主键索引的B+树叶子节点上存储了主键索引以及全部的数据(按照顺序)，如果主键索引是自增ID，那么只需要不断向后排列即可，如果是UUID，由于到来的ID与原来的大小不确定，会造成非常多的数据插入，数据移动，然后导致产生很多的内存碎片，进而造成插入性能的下降。

11. 字段尽量定义为not null，null值会占用更多的字节，且会在程序中造成很多与预期不符的情况。

12. count(*)会忽略所有的列，直接统计所有列数，不要使用count(列名)

13. 优化关联查询，确定ON或者USING子句中是否有索引；确保GROUP BY和ORDER BY只有一个表中的列，这样MySQL才有可能使用索引。

14. 对查询进行优化，应尽量避免全表扫描，首先应考虑在 where 及 order by 涉及的列上建立索引。

15. 应尽量避免在 where 子句中对字段进行 null 值判断，否则将导致引擎放弃使用索引而进行全表扫描。

https://juejin.cn/post/6844903824935632909
https://cloud.tencent.com/developer/article/1349819
https://www.cnblogs.com/cxuanBlog/p/12724257.html