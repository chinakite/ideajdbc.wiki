一个J2EE集成IdeaJDBC是很简单的事。

1. 根据[第三方类库](第三方类库)中的说明和项目需要，将相应的jar包加到项目中，并配置好classpath。
    （目前还没有将IdeaJDBC加入到maven库，相对成熟以后会加入）

2. 配置ideajdbc.properties文件
   ideajdbc.properties推荐放到项目的src下，IdeaJDBC会默认从这个位置加载，如果这里没有加载到，则会试图从WEB-INF下查找。如果你想自己命名该配置文件，你也可以调用以下代码来改变默认初始化行为：
    ```java
    IdeaJdbcConfiguration.initConfig("myideajdbc.properties");
    ```

3. 如果你不需要与spring集成，那么现在就可以用ideajdbc了。