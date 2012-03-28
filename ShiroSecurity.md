# Shiro Security
## Overview
### 1.权限模型
除了够简单，Shiro与SpringSecurity的不同在于支持权限判断与角色判断两套API，代码里既可以简单的判断hasRole("administrator")，也可以更准确的判断hasPermission("Order:Approve")。

实际上，大部分的应用都采用后者，角色只用来组织管理一堆权限的集合，而不会在最终代码(JSP, URL Filter, Java Code)里用作直接的权限判断。

而SpringSecurity和JAAS却都只支持基于角色判断的API，所以在以前的代码里都会别扭的把Role当Permission来使用("ROLE_User:Approve")。

当然Shiro也有个问题，对于Role的判断支持or的操作，对于Permission只支持and的，要在下个版本才会像SpringSecurity3那样可以自由的写表达式。

### 2.用户权限构造
另一个不同的地方是， SpringSecurity用户的权限在login时就构造好并保存在session中。如果中途改变用户或角色的权限，只能想办法把他踢走重登录才能生效。 而Shiro会在每次检验权限时才查询权限。当然，为了性能考虑，Shiro提供了起码两种权限缓存方案，详见后面的Caching小节。


### 3.权限控制
权限控制分为页面内容，URL，和Java代码三层。 老规矩是页面内容用taglib，URL的控制在applicationContext.xml里配置，java代码用Annotation。

页面内容的控制保证了善良的用户不会点击自己无权限的功能。而对于恶意用户，在URL还是Java层(又分Controller或Service两层)进行校验可按实际需求而定。

在mini-web中，因为所有JSP都已经在WEB-INF/下保护起来，不可能被直接访问，所有的页面访问都要经过Controller，所以使用Annotation达到的效果更好，URL级别只做用户是否登录的限制。

## Step by Step
###Step1. 创建一个login.jsp
默认的input框名字应该是userName,password和rememberMe。

如果登录出现异常，它会放一个叫"shiroLoginFailure"的requestAttribute, 内容则是Exception的类名, showcase中的login.jsp演示了对不同的异常显示不同的出错信息。

注意实际的login和logout操作都是由配置在applicationContext.xml中的shiroFilter来完成的，所以即使是在SpringMVC里写一个打酱油的Controller，它也只应该负责显示初始的login.jsp和登录如果失败再次显示login.jsp。

###Step2. 实现一个AuthorizingRealm
查找用户AuthenticationInfo的函数，包括用户名、密码及Salt。
查找权限的函数，Role与Permission均可。仅在CacheManager缓存不存在时被调用。
清理用户权限数据的函数。

另外showcase中的ShiroDbRealm还演示了一系列特别的需求：
1. 可抛出shiro提供的一些特殊异常，如用户已被冻结.
2. 如果密码不是明文存储的，需要在构造函数里指明密码匹配器,比如现在比较流行的，使用salt的，1024次 sha-1 hash。
3. 如果想在页面显示当前用户的更多信息，可以构造一个特定的用户对象，而不仅仅是用户的loginName.

###Step3. 更新AccountManager
在保存用户和保存权限组时，调用shiroDbRealm清理用户和全部用户的缓存。

###Step4. web.xml里ShiroFilter统统管起来
 用Shiro filter管住/*，注意这里spring的DelegatingFilterProxy，需要在applcationContext.xml里定义一个与filter-name 同名的bean

###Step5. applicationContext.xml中的配置
  最重要是ShiroFilter中filterChainDefinitions的配置，配置从上到下，以最上面的为准
 详细的解释在这里： http://shiro.apache.org/web.html#Web-defaultfilters， mini-web中applicationContext-shiro.xml的配置如下：

```
/login = authc
/logout = logout
/static/** = anon
/** = user
```
  authc filter 监听/login的POST请求(Get的不管)进行登录认证。如果成功就跳回前一个页面 或者上面配的successfulUrl，如果失败就forward到login page，不过这时候就是POST的，那个打酱油的LoginController要注意。
      
  logout filter 负责监听/logout，所以把"退出登录"的链接设为/logout即可
 
  /static/** 这些静态图片都不需要监控，轻轻放过，然后后面几个link就需要permission控制了。

  /** = user 最后保证除上述url外的所有url都必须是已登录的，未登录的用户访问会跳转到登录页面。

  另外RememberMe默认由cookie实现，有效时间一年，如果需要改变，配置新的RememberMeManager并注入SecurityManager.

###Step6. JSP内容控制
 http://shiro.apache.org/web.html#Web-taglibrary， 提供了那些必然有的标签，如<guest>表示只有未登录才显示(显示请登录)，<user>表示只有登录了才显示(显示请退出)，<hasPermission>检查权限等等.

 比较有趣是显示当前用户的标签，你可以在reaml登录时自定义一个用户对象(见step2)，然后用显示下面的标签想显示的属性。

    <principal property="firstName"/> 

###Step7. 方法级控制
在applicationContext.xml和spring mvc中加入AOP定义，见mini-web的applicationContext-shiro.xml

在方法上加入
```
    @RequiresPermissions("User:Edit")
```
如果要在controller上用annotation控制权限，spring-mvc.xml需要如下配置：

1.因为applicationContext-shiro.xml中的AOP管不到controller，因此需要在spring-mvc.xml中加入相同配置

2.添加统一的异常处理，用SimpleMappingExceptionResolver映射UnauthorizedException到eror/403.jsp， 因为出现此错误的用户基本都是恶意用户，因此403.jsp简单显示错误即可。


## SpringSide Core模块
### 1. TestHelper
有時候单元测试中会使用到Shiro Context中的用户，ShiroTestHelper提供了方法绑定和清除当前线程的Subject.  
但Subject本身也是不好创建的, Shiro的文档里推荐大家用MockObject，TestHelper也提供了实现.

##Tips 
### 1. 与Spring Data JPA集成的问题
   与Spring Data JPA同时使用时，ShiroFilterFacotryBean的BeanPostProcessor报找不到XXDao类，可能是Spring Data JPA的BeanPostProcessor还没完成自己的任务吧。一个workaround方法是在securitymanager的定义里加上depends-on="缺失Dao"的定义，强制Dao被初始化。

### 2. Cache
   如前所述，Shiro会在每次鉴权时重新获取用户的授权信息，一般需要用Cache缓存起来。  
   
   这也给用户管理和角色管理的代码添加了任务，一定要记得在更新数据后调用ShiroDB的清除缓存的API，清除某用户或全部用户的缓存。

   默认的Cache是JVM内的。如果是集群，最好使用shiro-ehcache模块，并配置Ehcache集群，基于RMI集群的配置方案积见[Ehcache](Ehcache)章节。Shiro的配置如下：

```xml
	<bean id="shiroCacheManager" class="org.apache.shiro.cache.ehcache.EhCacheManager">
		<property name="cacheManagerConfigFile" value="classpath:/security/ehcache-shiro-rmi.xml"/>
	</bean>
```

如果已存在另一个EhcacheManager，将配置文件的相关内容copy到那个EhcacheManager的定义文件里，然后把它注入到shiroCacheManager里。


```xml
	<bean id="shiroCacheManager" class="org.apache.shiro.cache.ehcache.EhCacheManager">
		<property name="cacheManager" ref="shiroEhcacheManager"/>
	</bean>

	<bean id="shiroEhcacheManager" class="org.springframework.cache.ehcache.EhCacheManagerFactoryBean">
		<property name="configLocation" value="classpath:/security/ehcacheCombined.xml" />
	</bean>	
```
    
   另外，如果应用有需要频繁认证的Restful接口(如每次调用都要认证一次，而不是一次登录慢慢使用)，可以把认证信息也缓存起来（以UserNamePasswordToken为key), 打开ShiroRealm中的选项。

```xml
<property name="authorizationCachingEnabled" value="true"/>
```

## 3. 与Jersey结合的Restful权限简单控制
见[Jersey](https://github.com/springside/springside4/wiki/Jersey)章节

[返回参考手册](https://github.com/springside/springside4/wiki/Reference)
