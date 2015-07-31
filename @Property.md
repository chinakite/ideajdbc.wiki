标识一个对象的某个属性为属性字段。

> **NOTE:** 我们认为任何一个Entity大部分属性都是有用的属性，因此每个Entity里的属性上不使用@Property注解也会被认为是一个需要持久化的字段，如果某个属性不希望被持久化，需要使用[@Transient](@Transient)注解标识。

* **dataItem**

    数据库字段名，非必须，如未配置则使用属性名转换为全大写后做为字段名。

* **type**
   
    字段类型，使用DataItemType枚举类配置，非必须，如果不配置则IdeaJDBC会试图根据属性的Java类型进行猜测。

* **length**

    字段长度，目前只在生成数据库表时起作用，未来计划加入存储前校验功能。

* **nullable**

    字段是否可空，目前只在生成数据库表时起作用，未来计划加入存储前校验功能。

* **defaultValue**

    字段默认值，目前只在生成数据库表时起作用，未来计划加入存储前自动生成功能。
    
使用示例：
```java
@Entity(dataSet="T_USER")
public class User {
    @Id(dataItem="C_ID", type=DataItemType.STRING, length=32, generator="uuid")
    private String id;

    @Property(dataItem="C_NAME", type=DataItemType.STRING, length=100, nullable=false)
    private String name;

    //Getter and Setter
    ...
    //
}
```