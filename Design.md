## Web
**MVC Framwork**： SpringMVC3.0 Restful的风格终于回归了MVC框架的本质，对比之下Struts2概念太复杂更新又太懒了。

**Template**：JSP2.0且尽量使用JSP EL而不是taglib，一向是SpringSide的推荐，Freemarker们始终有点小众。

**Layout Decoration**： 一直想要这种框架，但如Tiles们的配置都太复杂了，直到[SiteMesh](http://www.sitemesh.org/)的3.0版出现。

**Javascript Library**： 随大流用了[JQuery](http://www.jquery.com)。其实Dojo的面向对象语法更优美，但用户数和插件社区不如JQuery。

**CSS Framework**： 随便挑的[Blueprint CSS](http://blueprintcss.org/)，提供了简便的布局能力和基本的页面美化就够了。

## Database
**ORM Framework**
简单应用里，领域对象肯定是用JPA标注的。至于API用Hibernate还是JPA，因为那个极简便的DAO只要写接口就好了的[Spring-Data-JPA](http://www.springsource.org/spring-data/jpa)，所以选了JPA。当然，JPA的实现还是用[Hibernate](http://www.hibernate.org)。

对于追求高性能的应用，如mini-service这种Web服务系统，当然就是[MyBatis](http://code.google.com/p/mybatis/)了，如果项目再简单点，Spring JDBC也不错。

**Cache**:
在JVM里的缓存，最老牌最多人用的还是[Ehcache](http://ehcache.org/)。 

而中央式的缓存，[Memcache](http://memcached.org/)已经成为了事实标准，而且当主创撒手不管后，社区现在反而有着稳定的更新。 Client方面，比较稳健选择的还是老外的[Spymemcached](http://code.google.com/p/spymemcached/)。

## Services
**SOAP WebService** JAX-WS2.0的注解 + [CXF](http://cxf.apache.org/) 无疑是最成熟的，一说起Axis1/2我都要打冷颤。

 Jersey,
Shiro,
ActiveMQ,
Quartz

##Utilizes
Apache Commons3, Guava, JodaTime2, Jackson, Dozer, POI, Hibernate Validator

##Test
Junit, Selenium2,
Mockito + PowerMock

##Infrasture
JDK6, Jetty7， DBUnit