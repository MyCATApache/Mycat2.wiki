### [数据分片]HASH型分片算法-YYYYDD



#### YYYYDD

###### 仅用于分库

DD是一年之中的天数

(YYYY*366+DD)%分库数



```sql
create table travelrecord (
 ....
) ENGINE=InnoDB DEFAULT CHARSET=utf8 
dbpartition by YYYYMM(xxx) dbpartitions 8
tbpartition by xxx(xxx) tbpartitions 12;
```

