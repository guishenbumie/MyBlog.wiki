数据库索引，是数据库管理系统中一个排序的数据结构，以协助快速查询、更新数据库表中数据。索引的实现通常使用B树及其变种B+树。索引就相当于目录。

如果没有索引，一般来说执行查询时遍历整张表。

### 索引类型

1. 主键索引：数据列不允许重复，不允许为NULL，一个表只能有一个主键。

2. 唯一索引：数据列不允许重复，允许为NULL值，一个表允许多个列创建唯一索引。
> 可以通过 ALTER TABLE table_name ADD UNIQUE (column); 创建唯一索引

3. 普通索引：基本的索引类型，没有唯一性的限制，允许为NULL值。
> 可以通过ALTER TABLE table_name ADD INDEX index_name (column); 创建普通索引

4. 全文索引：是目前搜索引擎使用的一种关键技术。
> 可以通过ALTER TABLE table_name ADD FULLTEXT (column); 创建全文索引

### 索引的数据结构

MySQL中使用较多的索引有Hash索引，B+树索引；InnoDB存储引擎的默认索引实现为B+树索引，对于哈希索引来说，底层的数据结构就是哈希表，因此在绝大多数需求为单条记录查询的时候，可以选择哈希索引，查询性能最快；其余大部分场景，建议选择BTree索引。

由于hash表和B+树的区别，hash索引不支持索引排序、不支持模糊查询以及多列索引的最左前缀匹配，由于hash碰撞的因素，不稳定；B+树支持hash不支持的几种情况，稳定；且hash索引任何时候都避免不了回表查询数据，而B+树在符合某些条件(聚簇索引，覆盖索引等)的时候可以只通过索引完成查询。

**MyISAM**是非聚集索引，叶节点的data域存放的是数据记录的地址，MyISAM中索引检索的算法为首先按照B+Tree搜索算法搜索索引，如果指定的Key存在，则取出其data域的值，然后以data域的 值为地址，读取相应数据记录，MyISAM索引文件和数据文件是分离的，索引文件仅保存数据记录的地址。下图示例中有三列，Col1为主键：

![MyISAM](https://pic2.zhimg.com/80/v2-eaea1b509773f93b284b4d245c17054d_1440w.jpg)

**InnoDB**是聚集索引，InnoDB的数据文件本身就是索引文件，表数据文件本身就是按B+Tree组织的一个索引结构，这棵树的叶节点data域保存了完整的数据记录：

![InnoDB](https://pic3.zhimg.com/80/v2-102a96f8f65ffe3cbdf6894feabe76da_1440w.jpg)

### 为什么不用B-树，而使用B+树

https://github.com/guishenbumie/MyBlog/wiki/B树和B➕树

