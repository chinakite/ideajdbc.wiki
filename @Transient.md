标识一个对象的某个属性为非持久化字段。

> **NOTE:** 我们认为任何一个Entity大部分属性都是有用的属性，因此每个Entity里的属性上不使用@Property注解也会被认为是一个需要持久化的字段，如果某个属性不希望被持久化，必须使用**@Transient**注解标识。
    
使用示例：
```java
@Entity(dataSet="T_USER")
public class User {
    
    @Transient
    private static final long serialVersionUID = 5247563322004258311L;

    @Id(dataItem="C_ID", type=DataItemType.STRING, length=32, generator="uuid")
    private String id;

    //Getter and Setter
    ...
    //
}
```