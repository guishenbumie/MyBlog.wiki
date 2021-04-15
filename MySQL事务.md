事务是一个不可分割的数据库操作序列，也是数据库并发控制的基本单位，其执行的结果必须使数据库从一种一致性状态变到另一种一致性状态。事务是逻辑上的一组操作，要么都执行，要么都不执行。

### 事务四大特性（ACID）

1. 原子性（Atomicity）：事务是最小的执行单位，不允许分割。事务的原子性确保动作要么全部完成，要么完全不起作用；
2. 一致性（Consistency）：执行事务前后，数据保持一致，多个事务对同一个数据读取的结果是相同的；
3. 隔离性（Isolation）：并发访问数据库时，一个用户的事务不被其他事务所干扰，各并发事务之间数据库是独立的；
4. 持久性（Durability）：一个事务被提交之后。它对数据库中数据的改变是持久的，即使数据库发生故障也不应该对其有任何影响。

### 事务隔离级别

&emsp;&emsp;SQL标准定义的四个隔离级别为：

1. 读未提交（Read Uncommitted）：在READ COMMITED的事务隔离级别下，除了唯一性的约束检查以及外键约束的检查需要Gap Lock，InnoDB存储引擎不会使用Gap Lock的锁算法。这种隔离级别可以让当前事务读取到其它事务还没有提交的数据。这种读取应该是在回滚段中完成的。通过上面的分析，这种隔离级别是最低的，会导致引发脏读，不可重复读，和幻读。

```
//假设hero表中id=1是“乔峰”，那么在“读取未提交”模式下的脏读情况：
         session-1                         session-2
begin;                
                                       begin;
                                       update hero set name = '段誉' where id = 1;
select name from hero where id = 1;
//此时读取的name=段誉
commit;
                                       rollback;
//session-2的修改已经回滚了，id=1其实应该还是“乔峰”，但是session-1由于脏读，获取的是“段誉”
```

2. 读已提交（Read Committed）：这种隔离级别可以让当前事务读取到其它事务已经提交的数据。通过上面的分析，这种隔离级别会导致引发不可重复读，和幻读。

```
//假设hero表中id=1是“乔峰”，那么在“读已提交”模式下的不可重复读情况：
         session-1                         session-2
begin; 
select name from hero where id = 1;
//此时读取的name=乔峰            
                                       update hero set name = '段誉' where id = 1;
select name from hero where id = 1;
//此时读取的name=段誉
                                       update hero set name = '虚竹' where id = 1;
select name from hero where id = 1;
//此时读取的name=虚竹
```

3. 可重复读取（Repeatable Read）：这种隔离级别可以保证在一个事务中多次读取特定记录的时候都是一样的。通过上面的分析，这种隔离级别会导致引发幻读。

```
//假设hero表中id=1是“乔峰”，那么在“可重复读取”模式下的幻读情况：
         session-1                         session-2
begin; 
select name from hero where id > 0;
//此时读取的name只有乔峰            
                                       insert into hero(name) values('段誉');
select name from hero where id > 0;
//此时读取的name有乔峰和段誉两个，出选幻读
```

4. 串行（Serializable）：在SERIALIZBLE的事务隔离级别，InnoDB存储引擎会对每个SELECT语句后自动加上LOCK IN SHARE MODE，即给每个读取操作加一个共享锁，因此在这个事务隔离级别下，读占用锁了，一致性的非锁定读不再予以支持，一般不再本地事务中使用SERIALIZBLE的隔离级别，SERIALIZABLE的事务隔离级别主要用于InnoDB存储引擎的分布式事务。

考虑到性能，MySQL的隔离级别默认是可重复读取。