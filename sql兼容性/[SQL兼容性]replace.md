### replace兼容性

```
replace into [schema_name.]table(col1,col2,col3) values(value1,value2,value3)
```

单表
只会把SQL转发对应节点


全局表
把sql往配置的(多个)dataNode下发


分片表
带有分片字段的sql发往对应的dataNode
不带分片字段则往(多个)dataNode下发




##### 在分片表下

不支持 PARTITION 语法

不会触发全局序列号的功能,在对应的物理库没有对应的数据的时候会变成无自增值的插入语义