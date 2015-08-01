声明某个方法为AOP方式控制事务。

> **NOTE**: 目前只能基于SpringFramework使用。

* **type**

    事务类型，使用TxType枚举类配置，默认值为TxType.REQUIRED。

* **isolation**
   
    隔离级别，使用TxIsolation枚举类配置，默认值为TxIsolation.READ_COMMITED。

* **rollbackFor**

    哪些异常需要回滚，Class数组。

* **noRollbackFor**

    哪些异常不需要回滚，Class数组。

* **readOnly**

    是否只读事务，在只读事务中是不可以修改数据的，默认为false。
    
使用示例：
```java
    @IdeaJdbcTx(readOnly=true)
    public Transaction testQuery() {
        Db db = IdeaJdbc.db("mysql");
        User user = db.find(User.class, "1");
        assertEquals("1", user.getId());
        return db.getCurrentTransaction();
    }
```