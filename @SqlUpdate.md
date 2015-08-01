预配置SQL修改数据语句。

这个注解要配合[@Sql](@Sql)使用
    
使用示例：
```java
@Sql( 
	queries={},
        updates=
    	{
		@SqlUpdate(name="updateEmail", "UPDATE T_USER SET EMAIL = ? where C_ID = ?")
    	}
)

@Entity(dataSet="T_USER")
public class User implements Serializable{
    //...
}
```
配置后，查询可以这样使用：
```java
int rows = IdeaJdbc.sql(User.class, "updateEmail")
                   .setParameter(0, "kite.china@gmail.com")
                   .setParameter(1, "12345")
                   .execute();
```
