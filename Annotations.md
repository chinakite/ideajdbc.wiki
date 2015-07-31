IdeaJdbc是使用Annotation来进行映射配置的。目前使用的Annotation如下：

* **@Entity**

    标识一个对象是可映射的实体。注意，IdeaJDBC里的Entity都是无状态的，因此IdeaJDBC中没有持久态、游离态等概念，仅仅是一个对象而已。标识了@Entity注解的类在使用后会自动缓存映射配置，以减少多次使用反射的性能损耗。

    * **dataSet**

        表名
    
    使用示例：
    ```java
     @Entity(dataSet="T_USER")
     public class User {
        ...
     }
     ```