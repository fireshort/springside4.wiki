## System Protection OverView
系统保护有很多个维度：比如

* 在系统入口，根据系统运行情况的反馈进行限流。
* 对有Queue的地方，对Queue的长度进行限制保护。
* 对公共资源的访问，基于连接池提供重用与并发限制。
* 对远端资源/服务的访问，同样需要保护，比如fail fast，比如超时控制。

[NetFlix的Hystrix项目](https://github.com/Netflix/Hystrix)，提供了对远端/服务的访问，提供了良好的保护机制以防止单个服务崩溃造成的雪崩效应。

* 提供Fail Fast的短路保护机制
* 提供并发控制


[返回参考手册](Reference)