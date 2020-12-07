### delete兼容性



```

DELETE [IGNORE] FROM [schema_name.] tbl_name [WHERE where_condition]
```




单表
只会把SQL转发对应节点


全局表
把sql往配置的(多个)dataNode下发


分片表
带有分片字段的sql发往对应的dataNode
不带分片字段则往(多个)dataNode下发





##### 在分片表下

不支持删除多个表

不支持order/limit

不支持条件中使用子查询

