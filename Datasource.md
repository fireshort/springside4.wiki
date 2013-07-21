## 1. Tomcat JDBC
  [DBCP](http://commons.apache.org/dbcp/)作为老牌DataSource一统江湖很久，也很久没有更新了。但[Tomcat JDBC](http://tomcat.apache.org/tomcat-7.0-doc/jdbc-pool.html) 最近出来把它替换掉了，理由详见[Tomcat JDBC的自述](http://tomcat.apache.org/tomcat-7.0-doc/jdbc-pool.html#Introduction)，简单来说你又慢，又复杂。 所幸Tomcat JDBC完全兼容DBCP的旧属性，只要把spring配置文件里的class 名改掉就可以继续用了。

```xml
	<bean id="dataSource" class="org.apache.tomcat.jdbc.pool.DataSource" destroy-method="close">
			<!-- Connection Info -->
			<property name="driverClassName" value="${jdbc.driver}" />
			<property name="url" value="${jdbc.url}" />
			<property name="username" value="${jdbc.username}" />
			<property name="password" value="${jdbc.password}" />
		
			<!-- Connection Pooling Info -->
			<property name="maxActive" value="${dbcp.maxActive}" />
			<property name="maxIdle" value="${dbcp.maxIdle}" />
			<property name="defaultAutoCommit" value="false" />
		</bean>
```

  defaultAutoCommit=false好像是必须设置的，否则事务好像会不灵光。maxActive和maxIdle的默认值是100，可以自己设置一下。

  Idle连接的处理方式，但大于maxIdel后，连接return到池时直接丢弃。每5秒检查一次所有idle连接，idle超过60秒的回收(timeBetweenEvictionRunsMillis， minEvictableIdleTimeMillis)，默认不会在检查时执行validationQuery(如select 1 in mysql)，除非设置了testWhileIdle。为了避免validate query太过频繁，增强的validationInterval属性(默认30秒内)只会执行一次。有个初始initialSize，也就是minIdle，默认值是10。 另外DBCP中的numTestsPerEvictionRun属性已失效。

  maxWait(默认30秒)，如果池里已没有连接，会等到30秒才抛错。

  防止应用忘记retun collection，removeAbandoned默认为false，否则借出超过60秒(removeAbandonedTimeout)的连接就会被干掉。

还有[Tomcat JDBC的新feature](http://tomcat.apache.org/tomcat-7.0-doc/jdbc-pool.html#Tomcat_JDBC_Enhanced_Attributes)可供进一步阅读。

  bean定义里的destroy-method="close"也很重要。

  另外，温少的Druid连接池也是一个选择。

## 2. Spring Simple DataSource
  在某些场合，简简单单不想使用连接池也不想引入依赖包，可以直接使用Spring自带的DataSource--SimpleDriverDataSource(替代了以前的与OSGI的ClassLoader不兼容的DriverManagerDataSource。)

```xml
	<bean id="dataSource" class="org.springframework.jdbc.datasource.SimpleDriverDataSource">
		<property name="driverClass" value="${jdbc.driver}" />
		<property name="url" value="${jdbc.url}" />
		<property name="username" value="${jdbc.username}" />
		<property name="password" value="${jdbc.password}" />
	</bean>
```

## 3. Log4jdbc显示SQL

  想看实际产生的SQL，最简单的方法是在applicationContext.xml的entityManagerFactory的配置中，增加

```xml
<prop key="hibernate.show_sql">true</prop>
```
但hibernate自己的showsql看不到绑定的参数。如果要想看到实际执行的sql和实际绑定的参数，可以使用log4jdbc。
log4jdbc一共有三个分支，log4jdbc是原版，最讨厌的地方是不在Maven主仓库中，替代品之一log4jdbc-remix，但版本数太低也停止更新了，SpringSide最新采用的是前两者的继承者[log4jdbc-log4j2](https://code.google.com/p/log4jdbc-log4j2/)，JDK6用jdbc4.0版本，JDK7就用4.1。

支持SQL打印的步骤如下：

1. 打开application.properties里在原来的jdbc url的中间加上"log4jdbc"，如

```
jdbc.url=jdbc:log4jdbc:h2:file:~/.h2/quickstart;AUTO_SERVER=TRUE
```
2. log4jdbc-log4j2可输出到slf4j 或者log4j2，需要在resources里增加一个文件log4jdbc.log4j2.properties，并编写如下内容指定用slf4j，这是个新增的配置项:
```
log4jdbc.spylogdelegator.name=net.sf.log4jdbc.log.slf4j.Slf4jSpyLogDelegator
```

3.设置Logger，需要设置jdbc.sqltiming=INFO，连SQL带执行时间打印出来，如果只想看sql是jdbc.sqlonly=INFO，在logback.xml里如下：
```xml
<logger name="jdbc.sqltiming" level="INFO"/>
```

4.(可选)参照[log4jdbc-log4j2的文档](https://code.google.com/p/log4jdbc-log4j2/)，在log4jdbc.log4j2.properties文件中配置其他的log4jdbc参数。\
* log4jdbc.debug.stack.prefix，只显示调用栈的包名吻合正则表达式的语句。
* log4jdbc.sqltiming.warn.threshold，执行时间阀值，单位为ms，将Log级别调为Warning，则只会打印执行较慢的语句。
* log4jdbc.dump.sql.select/insert/update/delete， 过滤掉某些类型的语句。

[返回参考手册](Reference)