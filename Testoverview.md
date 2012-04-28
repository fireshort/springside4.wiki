#Test Overview

##Overview

 功能测试可以粗分为三种：

* 单元测试， 针对内部实现类的白盒测试。 
* 功能测试， 针对需求的黑盒测试，通常集中在某一个子系统。
* 集成测试， 将所有子系统与外部资源集成在一起的测试。

在SpringSide中演示了前两种测试。

##1.单元测试

单元测试又有完全使用Mock隔离的，和部分使用外部资源如数据库两类。

建议所有不直接依赖于外部资源(数据库，JMS等)都使用Mock的方式进行屏蔽隔离。 Mock的方案推荐Mokito+PowerMock，详见[Unit Test](Unit Test)章节。

有些依赖外部资源，如JPAMappingTest，或者需要大量的预设数据，或者所需对象由Spring通过FactoryBean创建等等，你直觉如果使用了Mock，测试的性价比就相当低时，就使用基于Spring Runner的测试。详见[Unit Test](Unit Test)章节。

##2.功能测试
推荐使用嵌入式jetty，实现容器外的测试，省去打包，部署的时间。Jetty只在整个测试过程中启动一次，详见[Jetty](Jetty)章节。
对于GUI界面的测试，暂时最好的依然是Selenium2。同样的使用JVM退出的钩子，Selenium只在整个过程中启动一次。
详见[Selenium2](Selenium2)章节。

##3.数据
###3.1 数据库
在单元测试中，推荐使用In-Memory的嵌入式H2，在功能测试中，可使用持久化到文件的嵌入式H2，也可以使用实际的生产数据库类型。

###3.2 DBUnit
对于测试与开发的默认数据，使用DBUnit的XML格式进行管理，用DBUnit而不是直接用sql文件的好处是既支持各种数据库，也容易阅读。
sql
DBUnit
RandomData

如上需要使用数据库时，最好使用H2的纯内存嵌入式版本，


## Spring Profile

## Maven运行
