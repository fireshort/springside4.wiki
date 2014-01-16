#What's new in 4.0

*  DAO框架转用[Spring Data JPA](SpringDataJPA) + [Hibernate 4.x](JPA)，同時增加[MyBatis](MyBatis)的演示。[Tomcat Jdbc](DataSource)数据库连接池取代被批又慢又复杂的DBCP。
*  MVC框架转用[Spring MVC 3](SpringMVC)，同时演示[SiteMesh 2.x](SiteMesh)，及JSP2.0的[直接用JSP编写的taglib](JSP#wiki-jsptaglib)。
*  Restful框架转用[Spring MVC + Spring RestTemplate](SpringRestful)， 同时简单演示CXF实现的[Jax-Rs规范](SpringRestful#wiki-jaxrs)。
*  CSS框架转用[Twitter Bootstrap2](Twitterbootstrap)。
*  安全框架转用[Apache Shiro](Shiro), 同时加强[安全与加密方面](Crypto)的演示。
*  演示[Redis](Redis)，计有Session、Timer、Scheduler、Master Elector四款。
*  演示[Hibernate Validator](HibernateValidator)验证WebService， 同时加强[JQuery Validation Plugin](JQueryValidationPlugin)的演示。
*  演示[Ehcache 2.5](Ehcache)的RMI集群， 升级[Spymemcached2.8](Memcached)的演示 及 [Google Guava](GuavaCache)的JVM内简单Cache。
*  演示[Jolokia](JMX) 将JMX Restful JSON化。
*  [Logback](log) 替换后来被批评并发时缓慢的Log4j1.2，[Logstash](Logstash)做日志的中央式处理。
*  其他系统特性，包括用[Hystrix](Hystrix)对访问资源进行并发、延时、短路控制，防止系统雪崩。[Monitor and Metrics](Monotior-and-Metrics) 包括了[Metrics Reporter](Metrics)和[Graphite](Graphite)。
*  对[所有Utils类](GeneralUtilizes)(SpringSide Core, Google Guava, Apache Commons Lange3, Jackson, JodaTime, Dozer...)的演示大升级。
*  单元测试转用[Mockito + PowerMock](UnitTest)的Mock组合。
*  [功能测试架构大升级](TestOverview)，[Spring Profile](Spring)管理多个运行环境，并演示[Selenium2.x](Selenium2)
*  性能测试，使用[JMeter](jmeter)发送请求和[JavaSimon](Profiler)度量方法调用与延时。
*  开发时[嵌入式Jetty](Jetty)的使用方法大升级， 同时演示基于嵌入式Jetty的[可运行War包](ExecutableWar)的打包。
*  [travis-ci](Travis-CI)集成测试将springside保护起来，并重新制定[Sonar](Sonar)的规则。
*  [m2e插件](Eclipse#21-m2eclipse)正式接班代替mvn eclipse:eclipse。
*  删除已过期演示: CXF的ws-security和ws附件协议,Flash Chart,POI, 驗證碼, JMX客户端,DBUnit。

## 进一步阅读 
* [完整ChangeLog](ChangeLog)