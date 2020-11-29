### [数据分片]HASH型分片算法-UNI_HASH



#### UNI_HASH

如果分片值是字符串则先对字符串进行hash转换为数值类型



###### 分库键和分表键是同键

分库下标=分片值%分库数量

分表下标=(分片值%分库数量)*分表数量+(分片值/分库数量)%分表数量



###### 分库键和分表键是不同键

分表下标= 分片值%分表数量

分库下标=分片值%分库数量



```
create table travelrecord (
 ....
) ENGINE=InnoDB DEFAULT CHARSET=utf8 
dbpartition by UNI_HASH (id) dbpartitions 6
tbpartition by UNI_HASH (id) tbpartitions 6;
```

