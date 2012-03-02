##Overview
  Ruby on Rails 一直有这种Web-page layout and decoration framework，用户只要定义页面核心的内容，框架会自动加上页头页脚，左边栏，右边栏之类的内容，在上述内容修改时无需批量修改页面。

  它的实现原理，无非是用一个Filter读取页面准备输出的内容，然后分析页面内容，将title,header, body插入到模板里再重新输出。听到这里，是不是忍不住想到性能一定不咋样？然后想想，和传统的在页面里include header.jsp 有什么区别？

  区别就是一个由页面自己控制include的内容，一个由框架控制include内容和layout。后者在layout方面的灵活性更大，而且每个页面都是一个完整的html页面，Eclipse里，那些header.jsp不会因为不完整而出红叉叉，内容页面也没有找不到include jsp的红叉叉，。 而且Sitemesh3号称会很快，性能小问题就捏着鼻子认了吧。

##配置
 Java以前也有这类小框架，但Apache Tiles目前的配置还是则么繁琐，貌似每个目录下都需要一个配置文件，只有SiteMesh3实现了简洁的集中配置，不过有个小郁闷是SiteMesh3出了Alpha2之后就没怎么更新了。

 springside中WEB-INF/sitemesh3.xml ，在下面的配置在覆盖上面的配置，所以/static 要放在下面.

 sitemesh判断是否需要干活时，首先判断路径没有被exclude掉，然后它其实默认也只修饰那些MIME-Type是test/html的，如果需要处理更多MIME type需要配置。另外Site对错误页面也不理不睬的，暂时没的设置。


```xml
<sitemesh>
  <mapping path="/*" decorator="/WEB-INF/layouts/default.jsp"/>
  <mapping path="/static/*" exclude="true"/>
</sitemesh>
```

###配置陷阱
1. 注意SiteMesh官网文档中的exclude有拼写错误，不要copy&paste。
2. 虽然官网例子的路径是/static/*， 但实际配置发现只有/static/能工作，不能有*.

[返回参考手册](https://github.com/springside/springside4/wiki/Reference)
