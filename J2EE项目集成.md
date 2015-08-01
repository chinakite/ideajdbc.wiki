一个J2EE项目集成IdeaJDBC是很简单的事。

1. 根据[第三方类库](第三方类库)中的说明和项目需要，将相应的jar包加到项目中，并配置好classpath。
    （目前还没有将IdeaJDBC加入到maven库，相对成熟以后会加入）

2. 配置ideajdbc.properties文件
   ideajdbc.properties推荐放到项目的src下，IdeaJDBC会默认从这个位置加载，如果这里没有加载到，则会试图从WEB-INF下查找。如果你想自己命名该配置文件，你也可以调用以下代码来改变默认初始化行为：
    ```java
    IdeaJdbcConfiguration.initConfig("myideajdbc.properties");
    ```
    配置文件详见[配置文件](配置文件)。

3. 如果你不需要与spring集成，那么现在就可以用ideajdbc了。

4. 如果你想使用AOP的方式控制事务，参见：[事务控制](事务控制)

5. 开始使用各种[Annotation](Annotations)注解实体，开始使用IdeaJDBC的愉快旅程吧！


## 最佳实践

1. 推荐使用一个Servlet类进行ideajdbc的初始化，这会提高ideajdbc的运行效率。

2. 推荐使用AOP方式控制事务，AOP的好处不多说啦，总之棒棒哒！