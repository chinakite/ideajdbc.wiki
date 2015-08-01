预配置SQL查询语句。

这个注解要配合[@Sql](@Sql)使用
    
使用示例：
```java
@Sql( 
	queries={
		@SqlQuery(name="all", sql="SELECT * FROM T_USER"),
		@SqlQuery(name="oldMan", sql="SELECT u.C_ID, u.NAME, EMAIL, AGE FROM T_USER u WHERE AGE > 30"),
		@SqlQuery(name="userOrder", sql="SELECT u2.C_ID as id, u2.NAME FROM (SELECT * FROM T_USER u1 WHERE u1.AGE > 30) u2")
	},
        updates={}
)

@Entity(dataSet="T_USER")
public class User implements Serializable{
    //...
}
```
配置后，查询可以这样使用：
```java
List<User> userList = IdeaJdbc.query(User.class, "all").list();
```
