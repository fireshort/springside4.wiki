## 1. Web
**MVC Framwork**： SpringMVC3.0 Restful的风格终于回归了MVC框架的简单本质，对比之下Struts2概念太复杂更新又太懒了。

**Template**：JSP2.0且尽量使用JSP EL而不是taglib，一向是SpringSide的推荐，Freemarker们始终有点小众, 而Thymeleaf与美工配合度非常高，可惜也是太少用户了。

**Layout Decoration**： Tiles的配置都太复杂了，[SiteMesh](https://github.com/sitemesh/sitemesh2)好些。

**Javascript Library**： 随大流用了[JQuery](http://www.jquery.com)。其实Dojo的面向对象语法更优美，但用户数和插件社区差了点。

**CSS Framework**： 随便挑的[Blueprint CSS](http://blueprintcss.org/)，提供了简便的布局能力和基本的页面美化。下个迭代会换成Twitter Bootstrap。

**JavaScript/CSS Compressor**: 还是随便选的[YUI Compressor](http://developer.yahoo.com/yui/compressor/)。

**Validation**: [JQuery Validation Plugin](http://bassistance.de/jquery-plugins/jquery-plugin-validation/)这种客户端校验的客户体验更好，而Spring MVC集成Hibernate Valiator的服务端校验则可以避免恶意用户跳过页面直接发送请求，校验规则也更多， 所以需要混合使用。

## 2. WebService
**SOAP WebService**： JAX-WS2.0的注解 + [Apache CXF](http://cxf.apache.org/) 无疑是最成熟的，一说起Axis1/2我都要打冷颤。

**Restful Service**： JAX-RS1.0的注解 + [Jersey](http://jersey.java.net/)，标准，单纯。CXF也提供Restful的能力，但总体不如Jersey贴心。如果同时有Web页面又不想用两个框架，Spring MVC也完全可以的。 如果追求极致的性能标，直接写Servlet也没啥。 

在Restful Client方面，暂时还没有JAX-RS标准，Jersey的Client是最好用的，比直接用Apache HttpClient或CXF的Client还有Spring的RestTemplate好用。

为了隔绝变化影响，隐藏细节，对外暴露的DTO和应用内部的领域对象是不同的类型，用[Dozer](http://dozer.sourceforge.net/)进行复制。

请求参数的校验，JSR303 Bean Validator的实现[Hibernate Validator](http://www.hibernate.org/subprojects/validator.html)没太多的竞争对手。

## 3. Database
**ORM Framework**： 快速开发的应用里，领域对象肯定是用JPA标注的。至于API用Hibernate还是JPA，因为那个极简便的，DAO只要写接口就好了的[Spring-Data-JPA](http://www.springsource.org/spring-data/jpa)，所以选了JPA。 当然，JPA的实现还是用[Hibernate](http://www.hibernate.org)。

追求高性能的应用，如mini-service这种Web服务，当然就是[MyBatis](http://code.google.com/p/mybatis/)了。如果项目再简单点，Spring JDBC其实也不错。

**Cache**： 在JVM里的缓存，最老牌最多人用的依然是[Ehcache](http://ehcache.org/)，一些更强大的DataGrid方案如HalzeCast，JBoss的Infinispan反而没什么人用。另外最简单的JVM内缓存是Guava的Cache。

而中央式的缓存，[Memcached](http://memcached.org/)已经成为了事实标准。而且当主创撒手不管后，社区现在反而有着稳定的更新。 Client方面，比较稳健选择的还是[Spymemcached](http://code.google.com/p/spymemcached/)。

## 3. Services
**Security Framework**： 选择[Apache Shiro](http://shiro.apache.org/)是因为SpringSecurity的代码复杂度已经超过了它的实际需要，扩展困难痛苦。另一个原因是SpringSecurity的基本API居然只支持基于角色的判断hasRole("Administrator")，而Shiro同时还支持我们其实更常用的基于Permission的判断(hasPermission("User:Edit"))。

**JMS**： [ActiveMQ](http://activemq.apache.org/)是最成熟JMS实现，JBoss的HornetQ同样只是喊得大声。但还有更复杂的AMQP协议的RabbmitMQ，或者ActiveMQ自己新出的Applo可以选择。 Spring自带的JMS封装很好用。

**Schedule**： 对于固定时间间隔的任务，JDK自带的Executor已足够好，简单的Cron式定时执行，Spring自带的Executor也能满足。[Quartz](http://quartz-scheduler.org/)更大的优势体现在保证集群中有且仅有一台服务器执行了任务。

**JMX**: [Jolokia](http://www.jolokia.org/)能将JMX中的MBean以Restful+JSON的方式暴露出来，使JMX这个古老的，在平台互通中显得有点封闭的协议重新焕发了青春。而Spring-JMX将普通POJO注释一下就变成MBean也非常方便。

## 4. Utilizes
**General**： [Apache Commons Lang](http://commons.apache.org/lang/)说是伴着我们长大的也不为过，3.0版连package名也改了，全面支持泛型。 [Guava](http://code.google.com/p/guava-libraries/) Google新鲜推出的优雅产品。但说它会一桶天下又不定，因为它有时候太新潮了，反而用不惯。比如StringUtils我还是喜欢用Apache的，IO也同样是[Apache Commons IO](http://commons.apache.org/io/)的好使。

**XML**: 用JDK自带的JAXB就算了，不折腾。

**JSON**: GSon虽然系出名门而且接口优雅，但[Jackson](http://jackson.codehaus.org/)的功能更加丰富到匪夷所思，而且比GSon快很多。

**Email**: Spring自带的Email封装挺好用的。

**Logging**: [Slf4j](http://www.slf4j.org/)作为入口，早就替代了Apache Common Logging了，下面的实现还是选[Log4j](http://logging.apache.org/log4j/1.2/index.html)，虽然明显作者的后作Logback的实现与功能都更好，但架不住实际用户少的问题。

最后，[Freemarker](http://www.freemarker.org/)虽然不用来做页面Template，平时用来生成点东西也不错的。 [JodaTime](http://joda-time.sourceforge.net/)这种要直接加入JDK的就不多说它了。[POI](http://poi.apache.org/)，[Apache HttpClient](http://hc.apache.org/)这些也没什么好说了。

## 5. Test
**Unit Test**: [JUnit](http://www.junit.org/)始终是正统，TestNG的功能如测试用例分组它也慢慢支持了。

**Mock**: [Mockito](http://code.google.com/p/mockito/)的API比老牌的EasyMock更为优雅，而[PowerMock](http://code.google.com/p/powermock/)则能配合Mockito完成static方法，函数内部new 出来的对象这些Mockito做不了的mock。

**Functional Test**:[Selenium](http://seleniumhq.org/)与WebDriver的合并后，最大改进是原来基于javascript的方案， 变成了直接调用浏览器的核心API，性能好了不少。

## 6. Develop Environment
  JDK6这样没什么兼容性问题又成熟得一塌糊涂的版本建议大家都升级吧。JDK7也不错，有G1垃圾收集器和Try-Catch新语法这种语法糖。 

  用[Jetty7](http://www.eclipse.org/jetty/)是因为它的嵌入式版本做得好，集成测试不用部署直接就开跑了。开发时一般也不用Eclipse插件，直接自己在代码里启动了，省下打包拷贝War文件的时间。

  用[H2 Database](http://www.h2database.com/)，既是嵌入式的，又可以持久化文件，性能还是嵌入式中最好的。

  用[DBUnit](http://www.dbunit.org)，可以像RoR的Yaml那样用XML定义数据库的系统默认数据或测试中的测试数据。

  用[Maven](http://maven.apache.org)，在项目构建脚本不复杂的时候的首选，否则就只能ant+ivy了，或者像hibernate和spring一样，用gradle.

  监控方面，使用JMX，同时通过Jolokia提供像MongoDB那样的Resful接口+JSON格式数据。 

  另外，用[Log4jdbc](http://code.google.com/p/log4jdbc/)在开发时查看实际执行的SQL。

  最后，用[Jenkins](http://www.jenkins-ci.org)做持续集成, [Sonar](http://www.sonarsource.org/)做代码质量检查，是大部分好项目的共同爱好。

## 7. 未来计划
  请看 [RoadMap] (http://github.com/springside/springside4/wiki/Roadmap) 。