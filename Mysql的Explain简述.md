&emsp;&emsp;explain指令可查看一个sql语句的执行计划，能够列出指定sql语句有无用到索引、有没有全表查询等信息，可以根据这些信息对自己的sql语句进行优化，非常实用的一个工具指令。

```
mysql> EXPLAIN SELECT * FROM users WHERE user_id = "12138";
+----+-------------+-------+------------+------+--------------------------------+--------------------------------+---------+-------+------+----------+-------+
| id | select_type | table | partitions | type | possible_keys                  | key                            | key_len | ref   | rows | filtered | Extra |
+----+-------------+-------+------------+------+--------------------------------+--------------------------------+---------+-------+------+----------+-------+
|  1 | SIMPLE      | users | NULL       | ref  | uniq_user_id_app_id | uniq_user_id_app_id | 202     | const |    1 |   100.00 | NULL  |
+----+-------------+-------+------------+------+--------------------------------+--------------------------------+---------+-------+------+----------+-------+
1 row in set (0.02 sec)
```

### id

&emsp;&emsp;sql的执行顺序，如果是子查询id会递增，id越大优先级越高。同样id大小，按列出的顺序从上到下执行。

### select_type

&emsp;&emsp;表示查询语句的类型

(1) SIMPLE：简单SELECT,不使用UNION或子查询等

(2) PRIMARY：查询中若包含任何复杂的子部分,最外层的select被标记为PRIMARY

(3) UNION：UNION中的第二个或后面的SELECT语句

(4) DEPENDENT UNION：UNION中的第二个或后面的SELECT语句，取决于外面的查询

(5) UNION RESULT：UNION的结果

(6) SUBQUERY：子查询中的第一个SELECT

(7) DEPENDENT SUBQUERY：子查询中的第一个SELECT，取决于外面的查询

(8) DERIVED：派生表的SELECT, FROM子句的子查询

(9) UNCACHEABLE SUBQUERY：一个子查询的结果不能被缓存，必须重新评估外链接的第一行

### table

&emsp;&emsp;表示该语句是关于哪一张表的。

### type

&emsp;&emsp;表示该语句在表中找到指定行的方式，非常有用的分析sql语句性能的指标，下面类型从上到下依次性能从差到好。

(1) ALL：Full Table Scan， MySQL将遍历全表以找到匹配的行

(2) index: Full Index Scan，index与ALL区别为index类型只遍历索引树

(3) range:只检索给定范围的行，使用一个索引来选择行

(4) ref: 表示上述表的连接匹配条件，即哪些列或常量被用于查找索引列上的值

(5) eq_ref: 类似ref，区别就在使用的索引是唯一索引，对于每个索引键值，表中只有一条记录匹配，简单来说，就是多表连接中使用primary key或者 unique key作为关联条件

(6) const、system: 当MySQL对查询某部分进行优化，并转换为一个常量时，使用这些类型访问。如将主键置于where列表中，MySQL就能将该查询转换为一个常量,system是const类型的特例，当查询的表只有一行的情况下，使用system

(7) NULL: MySQL在优化过程中分解语句，执行时甚至不用访问表或索引，例如从一个索引列里选取最小值可以通过单独索引查找完成

### possible_keys

&emsp;&emsp;查询涉及到的字段上若存在索引，则该索引将被列出，但不一定被查询使用。

### Key

&emsp;&emsp;key列显示MySQL实际决定使用的索引。

### key_len

&emsp;&emsp;表示索引中使用的字节数，可通过该列计算查询中使用的索引的长度，不损失精确性的情况下，长度越短越好。

### ref

&emsp;&emsp;表示上述表的连接匹配条件，即哪些列或常量被用于查找索引列上的值。

### rows

&emsp;&emsp;根据表统计信息及索引选用情况，估算的找到所需的记录所需要读取的行数。

### Extra

&emsp;&emsp;包含sql查询的详细信息。

(1) Using where：列数据是从仅仅使用了索引中的信息而没有读取实际的行动的表返回的，这发生在对表的全部的请求列都是同一个索引的部分的时候，表示mysql服务器将在存储引擎检索行后再进行过滤

(2) Using temporary：表示MySQL需要使用临时表来存储结果集，常见于排序和分组查询

(3) Using filesort：MySQL中无法利用索引完成的排序操作称为“文件排序”

(4) Using join buffer：改值强调了在获取连接条件时没有使用索引，并且需要连接缓冲区来存储中间结果。如果出现了这个值，那应该注意，根据查询的具体情况可能需要添加索引来改进能。

(5) Impossible where：这个值强调了where语句会导致没有符合条件的行。

(6) Select tables optimized away：这个值意味着仅通过使用索引，优化器可能仅从聚合函数结果中返回一行
