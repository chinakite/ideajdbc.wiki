IdeaJdbc是使用Annotation来进行映射配置的。目前使用的Annotation如下：

* `**@Entity**`

    标识一个对象是可映射的实体。注意，IdeaJDBC里的实体都是无状态的，因此IdeaJDBC中没有持久态、游离态等说法。标识了@Entity注解的类在使用后会自动缓存映射配置，以提高多次使用反射的效率。

    * `**dataSet**`

        表名