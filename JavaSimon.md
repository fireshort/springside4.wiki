## 选型
在性能调优时，要找出瓶颈便需要了解某些具体方法调用消耗的时间。有很多开源方案能满足这一点，几者之间相差毫厘而已

基于编码或AOP的：
* [JaMon](http://www.jamonapi.com/)，可能最为老牌，但也有很久没更新了。
* [JavaMelody](http://code.google.com/p/javamelody/)，LGPL的协议，而且管得太多了，连CPU、内存都管。
* [Perf4j](http://perf4j.codehaus.org)，web dashboard没有。
* [JavaSimon](http://code.google.com/p/javasimon/)，各方面正合适。

基于JVM整体profile的：VisualVM，EClipse Profiler，Yourkit 等。

##JavaSimon
Simon不是西蒙，是Simple Monitor的意思，太简单了，和其他几种monitor都差不多，几乎没什么好讲的，看[官方的简短文档](http://code.google.com/p/javasimon/wiki/JavaEE)就足够。

在showcase中作了演示。

1. pom.xml，加入java依赖

2. web.xml，加入dashboard

3. applicationContext-monitor.xml

4. 加入标签

