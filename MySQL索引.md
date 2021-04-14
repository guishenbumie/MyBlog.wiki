数据库索引，是数据库管理系统中一个排序的数据结构，以协助快速查询、更新数据库表中数据。索引的实现通常使用B树及其变种B+树。索引就相当于目录。

### 索引类型

1. 主键索引：数据列不允许重复，不允许为NULL，一个表只能有一个主键。

2. 唯一索引：数据列不允许重复，允许为NULL值，一个表允许多个列创建唯一索引。
> 可以通过 ALTER TABLE table_name ADD UNIQUE (column); 创建唯一索引

3. 普通索引：基本的索引类型，没有唯一性的限制，允许为NULL值。
> 可以通过ALTER TABLE table_name ADD INDEX index_name (column); 创建普通索引

4. 全文索引：是目前搜索引擎使用的一种关键技术。
> 可以通过ALTER TABLE table_name ADD FULLTEXT (column); 创建全文索引

### 