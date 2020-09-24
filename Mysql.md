# 各种sql语句表达（一定要去牛客LeetCode练习）
1. SELECT、UPDATE和DELETE语句  
1. 以及使用 Mysql 的 JOIN 来联合多表查询：
    * INNER JOIN（内连接,或等值连接）：获取两个表中字段匹配关系的记录。
    *  LEFT JOIN（左连接）：获取左表所有记录，即使右表没有对应匹配的记录。
    *  RIGHT JOIN（右连接）： 与 LEFT JOIN 相反，用于获取右表所有记录，即使左表没有对应匹配的记录。

1. 数据库之删除表数据delete和drop、truncate的用法
    * **drop**  
命令格式：drop table  tb      （---tb表示数据表的名字,下同）  
说明：删除内容和定义，释放空间。简单来说就是把整个表去掉.以后要新增数据是不可能的,除非新增一个表。
    * **truncate**  
命令格式：drop table  tb  
说明：删除内容、释放空间但不删除定义，数据表的结构还在，它只是清空表数据而已。
    * **delete**  
命令格式：delete table tb   或  delete table tb where 条件  
说明：删除内容不删除定义，不释放空间。delete table tb 虽然也是删除整个表的数据,但系统一行一行地删,效率较truncate低。
    * **三者比较**
        1. truncate table 在功能上与不带 WHERE 子句的 delete语句相同，二者均删除表中的全部行，但 truncate 比 delete速度快，使用的系统和事务日志资源少。

        1. delete 语句每次删除一行，并在事务日志中为所删除的每行记录一项，所以可以对delete操作进行rollback。而truncate 在各种表上无论是大的还是小的都非常快。truncate 是一个DDL语言，向其他所有的DDL语言一样，它将被隐式提交，不能对 truncate 使用ROLLBACK命令,如果有ROLLBACK命令Delete将被撤销，而 truncate 则不会被撤销。

        1. truncate当表被清空后表和表的索引讲重新设置成初始大小，而delete则不能。在对整个表和索引进行完全浏览时，经过 truncate 操作后的表比Delete操作后的表要快得多。

        1. truncate 不能触发任何Delete触发器,不能清空父表。

___
# 数据库事务
    BEGIN TRANSACTION  //事务开始
    SQL1
    SQL2
    COMMIT/ROLLBACK   //事务提交或回滚
定义:数据库事务是构成单一逻辑工作单元的操作集合
1.数据库事务可以包含一个或多个数据库操作,但这些操作构成一个逻辑上的整体。
2.构成逻辑整体的这些数据库操作,要么全部执行成功,要么全部不执行。
数据库事务可以包含一个或多个数据库操作,但这些操作构成一个逻辑上的整体。
2.构成逻辑整体的这些数据库操作,要么全部执行成功,要么全部不执行。
3.构成事务的所有操作,要么全都对数据库产生影响,要么全都不产生影响,即不管事务是否执行成功,数据库总能保持一致性状态。
4.以上即使在数据库出现故障以及并发事务存在的情况下依然成立。
