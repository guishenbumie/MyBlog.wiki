## 连接查询

### 内连查询

是指所有查询出的结果都是能够在连接的表中有对应记录的。

等值连接、不等值连接和自连接三种，下面是自连接：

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