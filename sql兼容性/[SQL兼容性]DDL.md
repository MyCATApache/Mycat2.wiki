### DDL兼容性

Mycat暂时只支持新增/删除 库和表



create database 会在prototype节点建立对应的物理库,所以客户端能马上执行show语句查询物理库的信息,但是在其他存储节点并不马上执行,直到物理表用到该物理库的时候才建立。



```sql
create database IF NOT EXISTS db1
```



create table 在已经存在表的情况下,会覆盖已经存在的表的数据,并根据生成的存储节点信息向存储节点执行建表操作。



全局表

```sql
CREATE TABLE db1.`customer` (
	`id` bigint NOT NULL AUTO_INCREMENT,
	`firstname` varchar(100) DEFAULT NULL,
	`lastname` varchar(100) DEFAULT NULL,
	`modified_date` date DEFAULT NULL,
	`created_date` date DEFAULT NULL,
	PRIMARY KEY (`id`)
) BROADCAST ENGINE = InnoDB CHARSET = utf8

BROADCAST是关键字
```

Mycat会查找配置的名字以c为首字符串的集群纳入该表的存储节点,并把sql添加if not existed关键字执行



单表,普通表,映射表,读写分离表

```sql
CREATE TABLE db1.`customer` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `firstname` varchar(100) DEFAULT NULL,
  `lastname` varchar(100) DEFAULT NULL,
  `modified_date` date  DEFAULT NULL,
  `created_date` date DEFAULT NULL
 ,    PRIMARY KEY (`id`)) ENGINE=InnoDB  DEFAULT CHARSET=utf8
```

Mycat会在prototype中执行此sql,把添加prototype为单表的存储节点



分片表

```sql
CREATE TABLE db1.`customer` (
	`id` bigint NOT NULL AUTO_INCREMENT,
	`firstname` varchar(100) DEFAULT NULL,
	`lastname` varchar(100) DEFAULT NULL,
	`modified_date` date DEFAULT NULL,
	`created_date` date DEFAULT NULL,
	PRIMARY KEY (`id`)
) ENGINE = InnoDB CHARSET = utf8
DBPARTITION BY hash(id) DBPARTITIONS 2
TBPARTITION BY hash(id) TBPARTITIONS 2
```

Mycat会在prototype中执行此sql,然后寻找当前名字首字母为c的集群纳入存储节点根据分片规则开始建库建表,需要注意的是prototype不会存储任何数据,仅仅在存储节点中进行存储.



建表语句支持PolarDB-X CREATE TABLE,但暂时不支持全局二级索引和影子库

https://help.aliyun.com/document_detail/71300.html





上述的配置仅仅描述,自动化DDL是如何生成配置的.如果涉及到自定义分片算法,自定义数据分布,请自己更改配置文件.





