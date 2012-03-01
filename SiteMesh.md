##Overview
  Ruby on Rails 一直有这种Web-page layout and decoration framework，用户只要定义页面核心的内容，框架会自动加上页头页脚，左边栏，右边栏之类的内容，在上述内容修改时无需批量修改页面。

  其实现原理，无非是用一个Filter读取页面准备输出的内容，然后分析页面内容，将title,header, body插入到模板里再重新输出。听到这里，是不是忍不住想到性能一定不咋样？然后想想，和传统的在页面里include header.jsp 有什么区别？

区别就是一个由页面自己控制layout，一个由框架控制layout。后者在layout方面的灵活性更大，还可以做到诸如在header的<title>中添加固定内容，而且页面本身会比较清爽，在Eclipse里没有红叉叉。 而且Sitemesh3号称会很快，性能小问题就捏着鼻子认了吧。

 Java以前也有这类小框架，但Apache Tiles目前的配置还是则么繁琐，貌似每个目录下都需要一个配置文件，只有SiteMesh3实现了简洁的集中配置，不过有个小郁闷是SiteMesh3出了Alpha2之后就没怎么更新了。

 springside中WEB-INF/sitemesh3.xml ，在下面的配置在覆盖上面的配置，所以/static/*要放在后面，忽略静态内容。

注意SiteMesh官网文档中的exclude有拼写错误，不要copy&paste。


```xml
<sitemesh>
  <mapping path="/*" decorator="/WEB-INF/layouts/default.jsp"/>
  <mapping path="/static/*" exclude="true"/>
</sitemesh>
```


