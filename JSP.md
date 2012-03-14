##Tips
1. 现在的project一般选Servlet2.5 和 JSTL1.2

2. web.xml里的头换成如下，就不会在Eclipse里一更改被卡死了。
```xml
<web-app xmlns="http://java.sun.com/xml/ns/javaee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
	version="2.5">
```
3. javax.servlet.jstl.jar 与standard.jar

jstl-1.2.jar已包含standard-1.1.2.jar 无需再声明。 而且jstl-1.2.jar在maven最好定义成provided，因为新的web server都带了相关实现，而且经常会撞车，就报那个 http://java.sun.com/jsp/jstl/core 找不到的讨厌错误。

这个错误真的好讨厌，现在failsave插件必须设置
```xml
<useSystemClassLoader>false</useSystemClassLoader>,
```
然后在创Jetty的时候加上

```java
webContext.setClassLoader(Thread.currentThread().getContextClassLoader());
```
才能保证各种情况下运行jetty和测试都不会报这个错误。

