## 1.Spring Data JPA
[Spring Data JPA](http://www.springsource.org/spring-data/jpa)在JPA上又做了一层封装，只要编写接口就够了，不用写一行实现代码，CRUD方法啦，分页啦，自动将findByLoginName()的方法定义翻译成适当的QL啦都由它包了：

```java
	public interface UserDao extends PagingAndSortingRepository<User, Long> {
		User findByLoginName(String loginName);
	}
```

使用上很简单，快速浏览一下下面的资料就够了。 

智能地翻译连Less,Not,And,Or都支持的方法名变成相应的JQL是它的一大卖点，比如下面的接口函数

```java
   User findByLoginNameOrEmail(String loginName, String email);
```

```sql
    select user from User user where user.loginName=? or email =?
```

更厉害的是嵌套的属性也能翻译

```java
   Task findByUserId(Long id)
```

```sql
   select task from Task task where task.user.id=?
```


它当然也可以直接用@Query在方法上标注复杂的查询语句。


预先封装好的分页与排序功能也是一大卖点，只要在接口定义时多丢一个Pageable或Sort参数就可以了，在Quickstart中有分页与排序的详细演示

```java
Page<Task> findByUserId(Long id, Pageable pageRequest);
```



只有一个坑爹的地方，如果要为UserDao扩展方法(而不是接口)，要新增一个UserDaoCustom接口，这时候，实现类的名字必须是UserDaoImpl，而不是UserDaoCustomImpl。

###资料
* [官方文档](http://static.springsource.org/spring-data/data-jpa/docs/current/reference/html/)
* [使用 Spring Data JPA 简化 JPA 开发](http://www.ibm.com/developerworks/cn/opensource/os-cn-spring-jpa/index.html) IBM DW上的中文版教程.

## 2.JPA
### 2.1 NamingStrategy ###
数据库的表名，列名与Entity对应的规则，最常见的一个需求是把LOGIN_NAME翻译成loginName，Hibernate提供了ImprovedNamingStrategy，
在JPA中可以这样设置：

```xml
	<bean id="entityManagerFactory" class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean"> 
		<property name="jpaProperties">
			<props>
				<prop key="hibernate.dialect">${hibernate.dialect}</prop>
				<prop key="hibernate.ejb.naming_strategy">org.hibernate.cfg.ImprovedNamingStrategy</prop>
			</props>
		</property>
	</bean>
```

### 2.2 测试
#### 测试所有Mapping的Case
在quickstart里有一个JpaMappingTest，会遍历所有Entity，执行一次select操作看entity上的JPA annotation有没有问题，必备

#### flush
hibernate很智能的，事务未提交前都不会轻易执行sql，为了让它执行，需要在测试用例里注入一个EntityManager
```java
	@PersistenceContext
	private EntityManager em;
```
然后在每个save操作后面，跟一句em.flush();

### 2.3  SpringSide Modules
暂时的Jpas里只有一个initLazyProperty(Object proxyed), 强制初始化对象的某个lazy load属性。

### 2.4 Mapping演示
1. 所有Entity都继承于同一个定义了主键的IdEntity
1. Showcase中Team与User的One to Many关系 及反向的User 与 Team的Many to One关系
1. Showcase中User与Role的Many to Many关系
1. Showcase中Team与Manager的One to One关系

### 2.5 Tips
#### @NamedQuery？
  在Entity的开头以@NamedQuery标注用到的sql，好处是JPA的实现会缓存这些JQL的编译结果，坏处就是在本来干净的Entity写满了JQL，而且那个name是一个字符串，不容易在IDE里快速定位到具体的语句。
  
  所以还是用静态变量在DAO里定义JQL算了。

### Weblogic的多管闲事
Weblogic因为号称支持JPA，所以也会去扫描META-INF/persistence.xml文件，造成这样那样的问题。一个简单的解决方法是把persistence.xml文件改名，比如jpa_persistence.xml，然后在entityManager定义的地方指定它。

```xml
<bean id="entityManagerFactory" class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean"> 
	<property name="persistenceXmlLocation" value="classpath*:META-INF/jpa_persistence.xml" />
</bean>
```

##3. Hibernate
##3.1 Hibernate二级缓存
1. Hibernate二级缓存非必需

  二级缓存主要用于按主键缓存对象及其关联的Collections。而对sql查询结果的缓存默认是不打开的，除非是非常静态，不怎么变化的数据集。
  因为很多普通的CRUD管理系统并不需要非常高的性能还存在集群同步的风险，非常高的性能的系统可能会用memcached并自行精确控制，因此Hibernate自带的2nd系统并不是标配，仅放在showcase里进行演示。

2. 新版的配置更新，原来的Provider写法
```xml
<prop key="hibernate.cache.provider_class">org.hibernate.cache.EhCacheProvider</prop>
<prop key="hibernate.cache.provider_configuration_file_resource_path">ehcache/ehcache-hibernate-local.xml</prop>
```
hibernate3.3后换成

```xml
<prop key="hibernate.cache.region.factory_class">org.hibernate.cache.ehcache.EhCacheRegionFactory</prop>
<prop key="net.sf.ehcache.configurationResourceName">ehcache/ehcache-hibernate-local.xml</prop>
```

##4. Log4jdbc
  如果要想看到实际执行的sql和实际绑定的参数，可以使用[log4jdbc](http://code.google.com/p/log4jdbc/)，而hibernate自己的showsql看不到绑定的参数。
  打开application.properties里jdbc driver换成log4jdbc的Driver，并在原来的jdbc url的中间加上log4jdbc
```
jdbc.driver=net.sf.log4jdbc.DriverSpy
jdbc.url=jdbc:log4jdbc:h2:file:~/.h2/quickstart;AUTO_SERVER=TRUE
```

然后在log4j.properties里定义log4jdbc的级别是info就行了。这里有两种选择：
```
#sql and execute time
log4j.logger.jdbc.sqltiming=INFO
#sql only
log4j.logger.jdbc.sqlonly=INFO
```
另外, 因为log4jdbc不在Maven中央库中，所以使用了一个替代品log4jdbc-remix.

[返回参考手册](Reference)