### **@Id**
标识一个对象的某个属性为主键字段。注意，IdeaJDBC目前只支持单字段主键，不支持复合主键。标识了@Id注解的类在同一个事务中会进行缓存处理，即如果已经查过某主键为12345的对象，同一事务中再次查询则不会与数据库交互，会直接返回。
* **dataItem**

    数据库字段名，非必须，如未配置则使用属性名转换为全大写后做为字段名。
    
使用示例：
```java
@Entity(dataSet="T_USER")
public class User {
    @Id(dataItem="C_ID", type=DataItemType.STRING, length=32, generator="uuid")
    private String id;

    //Getter and Setter
    ...
    //
}
```