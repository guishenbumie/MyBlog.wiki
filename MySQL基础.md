这个人的文档太全了https://blog.csdn.net/ThinkWon/article/details/104778621

## 数据库三大范式

第一范式：每个列都不可以再拆分。

第二范式：在第一范式的基础上，非主键列完全依赖于主键，而不能是依赖于主键的一部分。

第三范式：在第二范式的基础上，非主键列只依赖于主键，不依赖于其他非主键。

## binlog

MySQL 的二进制日志 binlog 可以说是 MySQL 最重要的日志，它记录了所有的 DDL 和 DML 语句（除了数据查询语句select、show等），以事件形式记录，还包含语句所执行的消耗的时间，MySQL的二进制日志是事务安全型的。binlog 的主要目的是复制和恢复。

binlog有三种格式：
1. statement模式下，每一条会修改数据的sql都会记录在binlog中。不需要记录每一行的变化，减少了binlog日志量，节约了IO，提高性能。由于sql的执行是有上下文的，因此在保存的时候需要保存相关的信息，同时还有一些使用了函数之类的语句无法被记录复制。
2. row级别下，不记录sql语句上下文相关信息，仅保存哪条记录被修改。记录单元为每一行的改动，基本是可以全部记下来但是由于很多操作，会导致大量行的改动(比如alter table)，因此这种模式的文件保存的信息太多，日志量太大。
3. mixed，一种折中的方案，普通操作使用statement记录，当无法使用statement的时候使用row。

## 数据类型

### MySQL的数据类型很多，常用的几种的一些建议
1. 经常变更的数据来说，CHAR比VARCHAR更好，因为CHAR不容易产生碎片。
2. 非常短的列，CHAR比VARCHAR在存储空间上更有效率。
3. 尽量避免使用TEXT/BLOB类型，查询时会使用临时表，导致严重的性能开销。
4. 尽量使用timestamp，空间效率高于datetime。

### varchar与char的区别

```
      char                                                varchar
1. 表示定长字符串，长度是固定的                               表示可变长字符串，长度是可变的
2. 如果插入数据的长度小于char的固定长度时，则用空格填充          插入的数据是多长，就按照多长来存储
3. 因为长度固定，所以存取速度要比varchar快很多，但会浪费空间      长度不固定，存取慢，但节省空间
4. 最多能存放的字符个数为255，和编码无关                       最多能存放的字符个数为65532
```

### int(10)、char(10)和varchar(10)的区别

1. int(10)的10表示显示的数据的长度，不是存储数据的大小；chart(10)和varchar(10)的10表示存储数据的大小，即表示存储多少个字符。
2. char(10)表示存储定长的10个字符，不足10个就用空格补齐，占用更多的存储空间；varchar(10)表示存储10个变长的字符，存储多少个就是多少个，空格也按一个字符存储，这一点是和char(10)的空格不同的，char(10)的空格表示占位不算一个字符

### float和double的区别

float类型数据可以存储至多8位十进制数，并在内存中占4字节；double类型数据可以存储至多18位十进制数，并在内存中占8字节。

## 存储引擎

MySQL中的数据、索引以及其他对象是如何存储的，是一套文件系统的实现。常用的存储引擎是MyISAM和InnoDB。

```
                   MyISAM                                                    InnoDB
1. 记录存储顺序     按记录插入顺序保存                                            按主键大小有序插入
2. 外键            不支持                                                      支持
3. 事务            不支持                                                      支持
4. 锁             仅表级别的锁                                                  行+表级别的锁
5. CRUD           查询更优                                                     插入、删除、更新更优
6. 索引           不支持hash索引，支持全文索引；                                  支持hash索引，不支持全文索引； 
                 索引的叶子节点存储的是行数据地址，需要再寻址一次才能得到数据          主键索引的叶子节点存储着行数据，主键索引非常高效
```

还有很多不同，MyISAM是MySQL最开始的存储引擎，现在基本上默认都是InnoDB。

## 连接查询

### 内连查询

是指所有查询出的结果都是能够在连接的表中有对应记录的。

```
//book表
id    b_name
1     天龙八部
2     雪中悍刀行
3     英雄志
4     搜神记
```
```
//character表
id    c_name     book_id
1     乔峰        1
2     徐凤年      2
3     李纯罡      2
4     卢云        3
5     李逍遥      null
```

现在查询出人物和他对应所在的书`select c.c_name, c.b_name from character c INNER JOIN book b ON c.book_id = b.id;`，查询结果：
```
c_name    b_name
乔峰      天龙八部
徐凤年    雪中悍刀行
李纯罡    雪中悍刀行
卢云      英雄志
```
"李逍遥"没有部分，所以结果中没有他

### 左/右外连接查询

左外连接是指以左边的表的数据为基准，去匹配右边的表的数据，如果匹配到就显示，匹配不到就显示为null。

右外连接同理，以右边的表的数据为基准，去匹配左边的表的数据，如果匹配到就显示，匹配不到就显示为null。

比如上面的book和character表，使用左外连接查询人物和他对应的书，`select c.c_name, c.b_name from character c LEFT JOIN book b ON c.book_id = b.id;`，查询结果：
```
c_name    b_name
乔峰      天龙八部
徐凤年    雪中悍刀行
李纯罡    雪中悍刀行
卢云      英雄志
李逍遥    null
```

### 全外连接

把两张表的字段都查出来，没有对应的值就显示null，但是注意：mysql是没有全外连接的(mysql中没有full outer join关键字)，想要达到全外连接的效果，可以使用union关键字连接左外连接和右外连接。

```
select c.c_name, c.b_name 
    from character c 
    LEFT JOIN book b 
    ON c.book_id = b.id
UNION
select c.c_name, c.b_name 
    from character c 
    RIGHT JOIN book b 
    ON c.book_id = b.id;
```
查询结果：
```
c_name    b_name
乔峰      天龙八部
徐凤年    雪中悍刀行
李纯罡    雪中悍刀行
卢云      英雄志
李逍遥    null
null     搜神记
```

## 联合查询

union：将多次查询(多条select语句), 在记录上进行拼接(字段不会增加)，两次查询的列数必须一致，union会去掉重复的行。如果不想去掉重复的行，可以使用union all。联合查询只要求字段一样, 跟数据类型无关，每一条select语句获取的字段数必须严格一致(但是字段类型无关)。如果使用UNION ALL，不会合并重复的记录行，因为没有去重操作，union all的效率更高。

`select * from book union select * from book;`
结果：
```
id    b_name
1     天龙八部
2     雪中悍刀行
3     英雄志
4     搜神记
```

`select * from book union all select * from book;`
结果：
```
id    b_name
1     天龙八部
2     雪中悍刀行
3     英雄志
4     搜神记
1     天龙八部
2     雪中悍刀行
3     英雄志
4     搜神记
```

在联合查询中: order by不能直接使用,需要对查询语句使用括号才行；另外，要order by生效: 必须搭配limit: limit使用限定的最大数即可.

```
(select * from book order by id limit 10)
union 
(select * from book order by id desc limit 10);
```

## 子查询

子查询: 查询是在某个查询结果之上进行的.(一条select语句内部包含了另外一条select语句).

1. 标量子查询

子查询是单行单列的情况：结果集是一个值，父查询使用：=、 <、 > 等运算符

```
//获取人物列表中内里最大的人的数据
select * from character where mp=(select max(mp) from character);
```
2. 列子查询

子查询是多行单列的情况：结果集类似于一个数组，父查询使用：in 运算符

//TODO 后面补下，举几个例子

### in和exists的区别

mysql中的in语句是把外表和内表作hash 连接，而exists语句是对外表作loop循环，每次loop循环再对内表进行查询。
1. 如果查询的两个表大小相当，那么用in和exists差别不大。
2. 如果两个表中一个较小，一个是大表，则子查询表大的用exists，子查询表小的用in。
3. not in 和not exists：如果查询语句使用了not in，那么内外表都进行全表扫描，没有用到索引；而not extsts的子查询依然能用到表上的索引。所以无论那个表大，用not exists都比not in要快。

## drop、delete和truncate的区别

```
            delete                               truncate                   drop
1. 回滚      可以                                  不可以                     不可以
2. 删除内容  表结构还在，删除表的全部或者一部分数据行    表结构还在，删除表中的所有数据  从数据库中删除表，所有的数据行，索引和权限也会被删除
3. 删除速度  慢，需要逐行删除                        快                         最快
```

## limit

LIMIT 子句可以被用于强制 SELECT 语句返回指定的记录数。LIMIT 接受一个或两个数字参数。参数必须是一个整数常量。如果给定两个参数，第一个参数指定第一个返回记录行的偏移量，第二个参数指定返回记录行的最大数目。初始记录行的偏移量是 0(而不是 1)

```
select * from xxx limit 5, 10;//检索记录行6-15

select * from xxx limit 95, -1;//检索记录行96-last

select * from xxx limit 5;//检索前5个记录
````

### 超大分页

MySQL并不是跳过offset行，而是取offset+N行，然后放弃前offset行，返回N行，当offset特别大时效率就非常低，要么控制返回的总页数，要么对超过特定阈值的页数进行SQL改写。

```
select * from xxx where age > 20 limit 1000000, 10;//一次取1000010条数据，只返回最后的10条
//可以修改为
select * from xxx where id in (select id from xxx where age > 20 limit 1000000, 10);//虽然也读取1000010条数据，但是由于索引覆盖，要查询的所有字段都在索引中，所以速度会很快
```

## sql的生命周期

1. 应用服务器与数据库服务器建立一个连接
2. 数据库进程拿到请求sql
3. 解析并生成执行计划，执行
4. 读取数据到内存并进行逻辑处理
5. 通过步骤一的连接，发送结果到客户端
6. 关掉连接，释放资源

## 大数据查询优化

1. 优化shema、sql语句+索引；
2. 第二加缓存，memcached, redis；
3. 主从复制，读写分离；
4. 垂直拆分，根据你模块的耦合度，将一个大的系统分为多个小的系统，也就是分布式系统；
5. 水平切分，针对数据量大的表，这一步最麻烦，最能考验技术水平，要选择一个合理的sharding key, 为了有好的查询效率，表结构也要改动，做一定的冗余，应用也要改，sql中尽量带sharding key，将数据定位到限定的表上去查，而不是扫描全部的表；

