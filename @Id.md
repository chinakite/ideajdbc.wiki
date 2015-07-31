### **@Id**
标识一个对象的某个属性为主键字段。注意，IdeaJDBC目前只支持单字段主键，不支持复合主键。标识了@Id注解的类在同一个事务中会进行缓存处理，即如果已经查过某主键为"12345"的对象，同一事务中再次查询则不会与数据库交互，会直接返回。

> **NOTE:** 我们认为任何一个Entity都应该有自己的主键字段，因此被**@Entity**标注的对象至少要有一个属性使用**@Id**注解，不然无法使用

* **dataItem**

    数据库字段名，非必须，如未配置则使用属性名转换为全大写后做为字段名。

* **type**
   
    字段类型，使用DataItemType枚举类配置，非必须，如果不配置则IdeaJDBC会试图根据属性的Java类型进行猜测。

* **length**

    字段长度，目前只在生成数据库表时起作用，未来计划加入存储前校验功能。

* **generator**

    主键生成策略，默认为uuid。IdeaJDBC会逐步扩充一些内置策略，目前只支持两种：
    * uuid
   
        生成UUID主键

    * assigned

        不自动生成手动分配主键

    IdeaJDBC支持用户自定义主键生成策略，只需要实现`com.ideamoment.ideadata.generator.ValueGenerator`接口
    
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