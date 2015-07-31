标识某个属性是有关联实体。

IdeaJDBC可以帮助你将查出来的结果组装成有关联关系的对象。这些对象需要使用@Ref注解才能使用。

> **NOTE:** 目前只能支持一层关联关系。

* **entityClass**

    关联实体类。

* **refProp**
   
    引用的属性名。

* **dataItem**

    字段名，在多对一关系时使用。
    
使用示例：
##### 多对一关系
```java
@Entity(dataSet="T_Order")
public class Order {

    @Ref
    private User user;

    //Getter and Setter
    ...
    //
}
```
##### 一对多关系
```java
@Entity(dataSet="T_USER")
public class User {

    @Ref(entityClass=Order.class)
    private List orders = new ArrayList();

    //Getter and Setter
    ...
    //
}
```