# 概述

IdeaJDBC是由IDEAMOMENT团队开发的用于方便操作关系型数据的SQL Mapping框架。

* 我们不喜欢Hibernate这种ORM框架的笨重，因为SQL本身有更强大的能力，良好的SQL语句可以让你的数据访问能力有几百倍的提升。
* 我们喜欢iBatis/MyBatis，但是不喜欢iBatis/MyBatis的使用方式，数据访问可以更简单、更优雅。

我们按照自己的方式设计、实现、使用这个框架，Just Do It!

# 设计目标

* 围绕SQL
  
  我们喜欢SQL，SQL是一门强大的命令式语言，它不仅仅是那点简单的insert/delete/update/select，它还有方便使用的函数、高效的索引、强大的计算能力。
* 简洁
* 高效
* 开发、测试友好
* 多库支持

# Features

目前已实现的功能有：
* SQL Mapping 和 CURD
* 事务控制
* Spring事务集成
* [JdbcDsLog-Exp](https://github.com/unclechen/jdbcdslog-exp)深度集成，在此感谢JdbcDsLog原作者与JdbcDsLog-exp贡献者USC，你们真的很棒
* 多数据库支持
