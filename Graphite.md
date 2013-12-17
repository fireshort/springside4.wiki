### 1. 介绍
* 官方文档 http://graphite.readthedocs.org
Graphite基于Python，有三部分
* Carboin：基于Twist的TCP Server，负责收集数据.
* Twist: 存储成类似于RRDTool格式的精度递减数据.
* Graphite-Web：提供一个基于Django的Web应用，支持Restful的URL，输出图片或JSON数据，支持在URL里带有各种有用的函数。不考虑性能，Graphite非常完美。

### 2. Install Graphite 0.9.12 on Windows
* [On Windows Details](Graphite-Windows) ，可能是全网唯一攻略。

### 3. Functions

### 4. HA 与 Scalable 部署
[Clustering Graphite](http://bitprophet.org/blog/2013/03/07/graphite/)

* Carbon-Relay 支持将数据同时复制到两台服务器上的Carbon-Cache，实现HA。
* Carbon-Relay 通过更多关于Name的正则表达式的配置，可以sharding不同数据到Carbon-Cache上，实现Sharding。
```
[example]
pattern = ^mydata\.foo\..+
servers = 10.1.2.3, 10.1.2.4:2004
```
* Graphite-Web 通过 local_settings.py里的CLUSTER_SERVERS和 CARBONLINK_HOSTS 两个变量，从多个数据源读取并汇总数据实现sharding。


### 5. Graphite vs RRDTool