预配置SQL语句。类似于iBatis/MyBatis的统一配置SQL语句功能，IdeaJDBC这个实现优点是统一位置，缺点是一旦维护修改需要重新编译。

这个注解要配合[@SqlQuery](@SqlQuery)和[@SqlUpdate](@SqlUpdate)使用
    
使用示例：
```java
@Sql( 
	queries={
		@SqlQuery(name="all", sql="SELECT * FROM T_USER"),
		@SqlQuery(name="oldMan", sql="SELECT u.C_ID, u.NAME, EMAIL, AGE FROM T_USER u WHERE AGE > 30"),
		@SqlQuery(name="userOrder", sql="SELECT u2.C_ID as id, u2.NAME FROM (SELECT * FROM T_USER u1 WHERE u1.AGE > 30) u2")
	},
	updates=
    	{
		@SqlUpdate(name="updateEmail", sql="UPDATE T_USER set EMAIL = ? where C_ID = ?")
    	}
)

@Entity(dataSet="T_USER")
public class User implements Serializable{
    //...
}
```