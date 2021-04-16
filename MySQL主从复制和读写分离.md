## 主从复制

主从复制：将主数据库中的DDL和DML操作通过二进制日志（BINLOG）传输到从数据库上，然后将这些日志重新执行（重做）；从而使得从数据库的数据与主数据库保持一致。

### 原理

![主从复制](https://imgconvert.csdnimg.cn/aHR0cHM6Ly91c2VyLWdvbGQtY2RuLnhpdHUuaW8vMjAxOC85LzIxLzE2NWZiNjgzMjIyMDViMmU?x-oss-process=image/format,png)

主：
> binlog线程：记录下所有改变了数据库数据的语句，放进master上的binlog中

从：
> io线程：在使用start slave 之后，负责从master上拉取 binlog 内容，放进自己的relay log（中继日志）中
>
> sql执行线程：顺序执行relay log中的语句，保证和master数据一致

### 作用

1. 主数据库出现问题，可以切换到从数据库。
2. 可以进行数据库层面的读写分离。
3. 可以在从数据库上进行日常备份。

## 读写分离

读写分离是依赖于主从复制。

