IdeaJDBC是由IDEAMOMENT团队开发的用于方便操作关系型数据的SQL Mapping框架。

* 我们不喜欢Hibernate这种ORM框架的笨重，因为SQL本身有更强大的能力，良好的SQL语句可以让你的数据访问能力有几百倍的提升。
* 我们喜欢iBatis/MyBatis，但是不喜欢iBatis/MyBatis的使用方式，数据访问可以更简单、更优雅。

我们按照自己的方式设计、实现这个框架，Just Do It!

目前已实现的功能有：
* SQL Mapping
* Spring事务集成
* [JdbcDsLog-Exp](https://github.com/unclechen/jdbcdslog-exp)深度集成，在此感谢JdbcDsLog原作者与JdbcDsLog-exp贡献者USC，你们真的很棒
