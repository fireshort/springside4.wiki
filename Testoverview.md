#Test Overview

未完成！！！！！

#Overview

 功能测试可以粗分为三种：

* 单元测试， 针对内部实现类的白盒测试。 
* 功能测试， 针对需求的黑盒测试，通常集中在某一个子系统。
* 集成测试， 将所有子系统与外部资源集成在一起的测试。

在SpringSide中主要演示了前两种测试。

##单元测试

单元测试又有完全使用Mock隔离的，和部分使用外部资源如数据库两类。

建议所有不直接依赖于外部资源(数据库，JMS等)都使用Mock的方式进行屏蔽隔离。 Mock的方案推荐Mokito+PowerMock，详见[Unit Test](Unit Test)。

有些依赖外部资源，如JPAMappingTest，或者需要大量的预设数据，或者所需对象由Spring通过FactoryBean创建等等，你直觉如果使用了Mock，测试的性价比就相当低时，就使用基于Spring Runner的测试。详见[Unit Test](Unit Test)。

##功能测试
嵌入式jetty

##数据
sql
DBUnit
RandomData

如上需要使用数据库时，最好使用H2的纯内存嵌入式版本，


## Spring Profile

## Maven运行
