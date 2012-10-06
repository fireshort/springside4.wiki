## Preparation
那种一点都不环保的100多M的傻瓜安装包不会再有了。你首先需要的是下载依赖包时的一点点耐心。

1. Install JDK 6.0+ and set the JAVA_HOME.
1. Install Maven 3.0.3+ and set the PATH. (如果机器不能直接上网, 请参照[Maven](Maven)章节设置代理或私服)

运行maven时，enforcer插件会对两者的版本进行强制检查。

## Contents
解压下载包后，会看到三个目录：

* Modules  -- SpringSide封装的代码: Parenth是公共的pom.xml文件, Core是一些使用率最高的核心代码, Extension是不一定会用上的扩展如Memcached Client, Test 则是测试用的封装.
* Examples -- QuickStart 与 Showcase 一小一大两个示例项目.
* Support  -- 其他杂项内容, 如H2的Console启动命令, Maven的常用命令, 生成新项目的模板，Sonar的规则等等.

## Run examples
有个醒目的quick-start.bat可以全自动运行，但都是标准的maven命令，自己敲一下键盘也可以:

1. 将所有module编译打包安装到Maven的本地仓库： 在modules目录运行mvn install
1. 为示例项目初始化数据库： 在你感兴趣的示例项目目录, 运行mvn antrun:run -Prefresh-db 
1. 启动示例项目： 在项目目录运行 mvn jetty:run  
  如果同时运行多个项目，需要加上不同的端口定义, 如 jetty:run -Djetty.port=8082  
  运行showcase时注意在MAVEN_OPTS中设置-XX:MaxPermSize=128m, 参照项目里的jetty.bat.

## User Story 
### QuickStart
  一个迷你的TodoList应用，任务管理是一个典型的CRUD场景，为了赶潮流还提供了任务管理的Restful API。
  而用户注册、用户资料修改，管理员后台用户管理可以作为很多项目的初始骨架。  

### Showcase
  一个五花八门的JavaEE技术大杂烩大派对，对应左边一溜菜单：
* 帐号管理, 将众多技术压缩在一起的综合演示
* 独立演示, 几个可以在界面上看到效果的演示
* 演示说明, 一些没法在界面上独立演示的技术，以纯文字说明了它所在的代码

## View code
依然是标准的Maven命令，在感兴趣的项目执行 mvn eclipse:eclipse 生成Eclipse项目文件，然后在Eclipse中import项目。

第一次用Maven，还要在Eclipse里设置Maven本地仓库的路径，在Preference->Java->Build Path->Classpath Variables中，new一个M2_REPO的变量，指向诸如C:\Users\your name\\.m2\repository的路径。

## Run Example in Eclipse
要在Eclipse里运行项目的话，推荐的做法是运行src/test/functional目录里面那个XXXServer.java，用嵌入式的Jetty启动项目。  
要保证Eclipse使用的是JDK而不是JRE(Preference->Java->Install JREs)。  

如果出现“java.lang.NoClassDefFoundError: org/springside/examples/quickstart/functional/QuickStartServer”的错误，点一下Project->Clean撞一下大运。 也可能你前面不是用mvn eclipse:eclipse生成Eclipse项目文件，而是用了m2Elipse插件导入或者是干脆是用IDEA/NetBeans，注意将src/test/functional 加到项目的build path里。

## Real server and database
   用package.bat生成war部署到服务器即可， 已在Tomcat7与JBoss7中测试通过。  
   如果希望使用Oracle或者Mysql作为生产环境数据库，详见[DataBase](DataBase)章节。

<a name="GenerateProject"/>
## Create new project base on SpringSide
使用Maven的Archetype插件，可以基于Quickstart项目，创建自己的项目。    
确保support/maven-archetype中的内容已被install后，双击根目录中的generate-project.bat，交互输入如下信息：

1. 选择springside quickstart模板
1. groundId, 如com.mycompany
1. artifactId, 如myproject
1. version, 如1.0.0-SNAPSHOT
1. package，如com.mycompany.myproject

最后再输入Quickstart模板两个特有的属性:

1. projectName，用于在页面上显示的title，如MyProject
1. tablePrefix，用于在数据库表中加上前缀，如my_

新项目就会生成在./genterated-projects里

## And then?
然后，可以先看一下[设计与选型文档](Design), 然后参考[CRUD页面教程](Tutorial)开始编写自己的管理界面。