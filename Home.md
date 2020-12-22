# 分布式数据库中间件Mycat2
### 软件介绍

Mycat2是Mycat社区开发的一款分布式关系型数据库(中间件)。它支持分布式SQL查询，兼容MySQL通信协议，以Java生态支持多种后端数据库，通过数据分片提高数据查询处理能力。

以下是常用文档,更多文档请看右侧栏。

## 简介

- [软件介绍](https://github.com/MyCATApache/Mycat2/wiki/%5B%E7%AE%80%E4%BB%8B%5D%E8%BD%AF%E4%BB%B6%E4%BB%8B%E7%BB%8D)
- [软件架构](https://github.com/MyCATApache/Mycat2/wiki/%5B%E7%AE%80%E4%BB%8B%5D%E8%BD%AF%E4%BB%B6%E6%9E%B6%E6%9E%84)
- [环境要求](https://github.com/MyCATApache/Mycat2/wiki/%5B%E7%AE%80%E4%BB%8B%5D%E8%BD%AF%E4%BB%B6%E7%8E%AF%E5%A2%83%E8%A6%81%E6%B1%82)
- [应用场景](https://github.com/MyCATApache/Mycat2/wiki/%5B%E7%AE%80%E4%BB%8B%5D%E5%BA%94%E7%94%A8%E5%9C%BA%E6%99%AF)
- [使用限制](https://github.com/MyCATApache/Mycat2/wiki/%5B%E7%AE%80%E4%BB%8B%5D%E4%BD%BF%E7%94%A8%E9%99%90%E5%88%B6)
- [安装与启动](https://github.com/MyCATApache/Mycat2/wiki/%5B%E7%AE%80%E4%BB%8B%5D%E5%AE%89%E8%A3%85%E4%B8%8E%E5%90%AF%E5%8A%A8)
- [入门Mycat2](https://github.com/MyCATApache/Mycat2/wiki/%5B%E7%AE%80%E4%BB%8B%5D%E5%85%A5%E9%97%A8Mycat2)



## 配置

- [配置结构](https://github.com/MyCATApache/Mycat2/wiki/%5B%E9%85%8D%E7%BD%AE%5D%E9%85%8D%E7%BD%AE%E7%BB%93%E6%9E%84)
- [server](https://github.com/MyCATApache/Mycat2/wiki/%5B%E9%85%8D%E7%BD%AE%5Dserver)
- [user](https://github.com/MyCATApache/Mycat2/wiki/%5B%E9%85%8D%E7%BD%AE%5Duser)
- [datasource](https://github.com/MyCATApache/Mycat2/wiki/%5B%E9%85%8D%E7%BD%AE%5Ddatasource)
- [cluster](https://github.com/MyCATApache/Mycat2/wiki/%5B%E9%85%8D%E7%BD%AE%5Dcluster)
- [schema](https://github.com/MyCATApache/Mycat2/wiki/%5B%E9%85%8D%E7%BD%AE%5Dschema)
- [sequence](https://github.com/MyCATApache/Mycat2/wiki/%5B%E9%85%8D%E7%BD%AE%5Dsequence)
- [使用注解更新配置](https://github.com/MyCATApache/Mycat2/wiki/%E6%B3%A8%E8%A7%A3)



## SQL兼容性

- [简介](https://github.com/MyCATApache/Mycat2/wiki/%5BSQL%E5%85%BC%E5%AE%B9%E6%80%A7%5D%E7%AE%80%E4%BB%8B)
- [多语句](https://github.com/MyCATApache/Mycat2/wiki/%5BSQL%E5%85%BC%E5%AE%B9%E6%80%A7%5D%E5%A4%9A%E8%AF%AD%E5%8F%A5)
- [服务器预处理](https://github.com/MyCATApache/Mycat2/wiki/%5BSQL%E5%85%BC%E5%AE%B9%E6%80%A7%5D%E6%9C%8D%E5%8A%A1%E5%99%A8%E9%A2%84%E5%A4%84%E7%90%86)
- [select](https://github.com/MyCATApache/Mycat2/wiki/%5BSQL%E5%85%BC%E5%AE%B9%E6%80%A7%5Dselect)
- [函数](https://github.com/MyCATApache/Mycat2/wiki/%5BSQL%E5%85%BC%E5%AE%B9%E6%80%A7%5D%E5%87%BD%E6%95%B0)
- [insert](https://github.com/MyCATApache/Mycat2/wiki/%5BSQL%E5%85%BC%E5%AE%B9%E6%80%A7%5Dinsert)
- [replace](https://github.com/MyCATApache/Mycat2/wiki/%5BSQL%E5%85%BC%E5%AE%B9%E6%80%A7%5Dreplace)
- [delete](https://github.com/MyCATApache/Mycat2/wiki/%5BSQL%E5%85%BC%E5%AE%B9%E6%80%A7%5Ddelete)
- [DDL](https://github.com/MyCATApache/Mycat2/wiki/%5BSQL%E5%85%BC%E5%AE%B9%E6%80%A7%5DDDL)



## 客户端

- [连接测试](https://github.com/MyCATApache/Mycat2/wiki/%5B%E5%AE%A2%E6%88%B7%E7%AB%AF%5D%E8%BF%9E%E6%8E%A5%E6%B5%8B%E8%AF%95)



## 数据分片

- [分片算法简介](https://github.com/MyCATApache/Mycat2/wiki/%5B%E6%95%B0%E6%8D%AE%E5%88%86%E7%89%87%5D%E5%88%86%E7%89%87%E7%AE%97%E6%B3%95%E7%AE%80%E4%BB%8B)
- [规则分片](https://github.com/MyCATApache/Mycat2/wiki/%5B%E8%8C%83%E5%9B%B4%E5%88%86%E7%89%87%5D%E8%A7%84%E5%88%99%E5%88%86%E7%89%87)
- [MOD_HASH](https://github.com/MyCATApache/Mycat2/wiki/%5B%E5%93%88%E5%B8%8C%E5%88%86%E7%89%87%5DMOD_HASH)
- [UNI_HASH](https://github.com/MyCATApache/Mycat2/wiki/%5B%E5%93%88%E5%B8%8C%E5%88%86%E7%89%87%5DUNI_HASH)
- [RANGE_HASH](https://github.com/MyCATApache/Mycat2/wiki/%5B%E5%93%88%E5%B8%8C%E5%88%86%E7%89%87%5DRANGE_HASH)
- [RIGHT_SHIFT](https://github.com/MyCATApache/Mycat2/wiki/%5B%E5%93%88%E5%B8%8C%E5%88%86%E7%89%87%5DRIGHT_SHIFT)
- [WEEK](https://github.com/MyCATApache/Mycat2/wiki/%5B%E5%93%88%E5%B8%8C%E5%88%86%E7%89%87%5DWEEK)
- [YYYYDD](https://github.com/MyCATApache/Mycat2/wiki/%5B%E5%93%88%E5%B8%8C%E5%88%86%E7%89%87%5DYYYYDD)
- [YYYYMM](https://github.com/MyCATApache/Mycat2/wiki/%5B%E5%93%88%E5%B8%8C%E5%88%86%E7%89%87%5DYYYYMM)
- [YYYYWEEK](https://github.com/MyCATApache/Mycat2/wiki/%5B%E5%93%88%E5%B8%8C%E5%88%86%E7%89%87%5DYYYYWEEK)
- [DD](https://github.com/MyCATApache/Mycat2/wiki/%5B%E5%93%88%E5%B8%8C%E5%88%86%E7%89%87%5DDD)
- [MM](https://github.com/MyCATApache/Mycat2/wiki/%5B%E5%93%88%E5%B8%8C%E5%88%86%E7%89%87%5DMM)
- [MMDD](https://github.com/MyCATApache/Mycat2/wiki/%5B%E5%93%88%E5%B8%8C%E5%88%86%E7%89%87%5DMMDD)



## 开发

[开发环境](https://github.com/MyCATApache/Mycat2/wiki/%5B%E5%BC%80%E5%8F%91%5D%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83)



## 社区

[issues](https://github.com/MyCATApache/Mycat2/wiki/%5B%E7%A4%BE%E5%8C%BA%5Dissues)

[参与开发](https://github.com/MyCATApache/Mycat2/wiki/%5B%E7%A4%BE%E5%8C%BA%5D%E5%8F%82%E4%B8%8E%E5%BC%80%E5%8F%91)

[贡献者](https://github.com/MyCATApache/Mycat2/wiki/%5B%E7%A4%BE%E5%8C%BA%5D%E8%B4%A1%E7%8C%AE%E8%80%85)