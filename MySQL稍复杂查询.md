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

select后面：仅仅支持标量子查询。

from后面：支持表子查询。

where或having后面：支持标量子查询（单列单行）、列子查询（单列多行）、行子查询（多列多行）

exists后面（即相关子查询）：表子查询（多行、多列）

1. 标量子查询

子查询是单行单列的情况：结果集是一个值，是指子查询返回的是单一值的标量，如一个数字或一个字符串，也是子查询中最简单的返回形式。父查询使用：=、 <、 > 等运算符

```
//获取人物列表中内里最大的人的数据
select * from character where mp=(select max(mp) from character);
```
2. 列子查询

子查询是多行单列的情况：结果集类似于一个数组，该结果通常来自对表的某个字段查询返回，父查询使用：in(not in) 运算符等

```
//获取雪中悍刀行的人物，当然，这个sql有点蠢，只是为了表示列子查询的例子
select * from character where book_id in (select id from book where b_name = '雪中悍刀行');
```

3. 行子查询

子查询是单行多列的情况：该子查询的结果通常是对表的某行数据进行查询而返回的结果集。

```
SELECT * FROM table1 WHERE (1,2) = (SELECT column1, column2 FROM table2)
SELECT * FROM article WHERE (title,content,uid) = (SELECT title,content,uid FROM blog WHERE bid=2)
```

4. 表子查询

结果集一般为多行多列：指子查询返回的结果集是 N 行 N 列的一个表数据。

```
SELECT * FROM article WHERE (title,content,uid) IN (SELECT title,content,uid FROM blog)
```

## 聚合函数

在一个行的集合（一组行）上进行操作，对每个组给一个结果。

```
//表salary_tab
userid  salary
1       1000.00
2       2000.00
3       3000.00
4       NULL
5       1000.00
```

### count计数函数
```
select count(*) from salary_tab where salary='1000';//返回表中满足where条件的行的数量
=>
count(*)
2

select count(*) from salary_tab;//没有条件，默认统计表数据行数
=>
count(*)
5

select count(salary) from salary_tab;//返回列值非空的行的数量
=>
count(salary)
4

select count(distinct salary) from salary_tab;//返回列值非空的、并且列值不重复的行的数量
=>
count(distinct salary)
3

...
```

### max/min统计列中的最大/最小值函数

```
select max(salary) from salary_tab;
=>
max(salary)
3000.00

select min(salary) from salary_tab;
=>
min(salary) 
1000.00
```

如果统计的列中只有NULL值，那么MAX和MIN就返回NULL

### sum/avg和/平均数函数

```
select sum(salary) from salary_tab;
=>
sum(salary)
7000.00

select avg(salary) from salary_tab;//表中列值为null的行不参与计算
=>
avg(salary)
1750.000000 

select avg(ifnull(salary,0)) from salary_tab;//要想列值为NULL的行也参与组函数的计算，必须使用IFNULL函数对NULL值做转换。
=>
avg(ifnull(salary,0)) 
1400.000000 
```

## 分组

group by语法可以根据给定数据列的每个成员对查询结果进行分组统计，最终得到一个分组汇总表。

group by 必须出现在where之后 order by 之前。

通过select在返回集字段中，这些字段要么就要包含在group by语句后面，作为分组的依据，要么就要被包含在聚合函数中。

可以将group by操作想象成如下的一个过程：首先系统根据select语句得到一个结果集；然后根据分组字段，将具有相同分组字段的记录归并成了一条记录。这个时候剩下的那些不存在与group by语句后面作为分组依据的字段就很有可能出现多个值，但是目前一种分组情况只有一条记录，一个数据格是无法放入多个数值的，所以这个时候就需要通过一定的处理将这些多值的列转化成单值，然后将其放在对应的数据格中，那么完成这个步骤的就是前面讲到的聚合函数，这也就是为什么这些函数叫聚合函数了。

```
select salary,count(*) from salary_tab where salary>=2000 group by salary;//指定一个列进行分组
=>
salary    count(*)
2000.00   1
3000.00   1

select userid,count(salary) from salary_tab where salary>=2000 group by salary,userid;//指定多个分组列，‘大组中再分小组’
=>
userid    count(salary)
2         1
3         1

select playerno from PENALTIES where count(*)>1 group by playerno;
//这个会执行失败，不能使用WHERE子句对分组后的结果进行过滤；不能在WHERE子句中使用组函数，仅用于过滤行
//因为WHERE子句比GROUP BY先执行，而组函数必须在分完组之后才执行，且分完组后必须使用having子句进行结果集的过滤。
//where子句在分组前对记录进行过滤；having子句在分组后对记录进行过滤
//改为
select salary,count(*) from salary_tab where salary>=2000 group by salary having count(*)>=0;
=>
salary    count(*)
2000.00   1
3000.00   1
```

在MYSQL中使用GROUP BY对表中的数据进行分组时，GROUP BY X意思是将所有具有相同X字段值的记录放到一个分组里，GROUP BY X, Y意思是将所有具有相同X字段值和Y字段值的记录放到一个分组里。