## Preparation
那种一点都不环保的100多M的傻瓜安装包不会再有了。你需要:

1. Install JDK 6.0+ and set the JAVA_HOME.
2. Install Maven 3.0+, Ant 1.8+ and set the PATH. 
3. Download maven-ant-tasks.jar from maven site and put it in Ant's lib dir.
(努力消除对Ant的依赖中)

## Contents
解压下载包后，会看到三个目录：

* Modules  -- SpringSide封装的代码。parent是公共的pom.xml，core是一些使用率最高的核心代码，extension是不一定会用上的扩展。
* Examples -- 三个主要的示例项目，不再重复。
* Support  -- 其他杂项内容，如ActiveMQ服务器的推荐配置文件，Eclipse的推荐Formatter等等。

## Run examples
有个醒目的quick-start.bat可以运行，但都是标准的maven命令，自己敲一下键盘也可以。

进入modules目录里，依次为parent,core,extension 运行mvn install，编译打包安装到Maven的本地仓库。

进入support/h2目录里，执行mvn java:exec将H2数据库运行起来。

进入examples目录，对你感兴趣的项目执行 mvn jetty:run。如果想同时运行，需要加上不同的端口定义，如 jetty:run -Djetty.port=8082

哦，忘了，还要在项目里执行 ant-f bin/db/build.xml init-db 初始化数据。

## View codes
依然是标准的Maven命令，在感兴趣的项目执行 mvn eclipse:eclipse 生成Eclipse项目文件。

要在Eclipse里运行项目的话，推荐的做法是运行test/src目录里面那个Start.java

