##Overview
  Jetty作为嵌入式的Servlet服务器，用途非常广泛：

* 在开发时，我们用它在Eclipse里直接启动应用，而不是使用诸如Eclipse的Tomcat插件，先把几十兆应用打包，然后再copy到某个目录后再启动。在mini-web,mini-service的测试目录里，都放着一个MiniWebServer.java，MiniService.jar之类的文件。
* 在功能测试时，我们用它实现容器外的测试，直接在用例里启动Jetty，而不是先将应用打包部署到容器。在各个项目的BaseFunctionalTest中有演示。
* 甚至很多项目在运行期，也可以直接使用Jetty，实现微服务，详见[Executable War](ExecutableWar)章节。

##JettyFactory in SpringSide Core
JettyFactory 提供createServerInSource(int port, String contextPath)的函数，以src/main/webapp为Web应用目录创建Web　Server.

函数里有三个关键的设置：

一个是JVM退出时关闭Jetty的钩子，这样子就可以在整个功能测试时启动一次Jetty，然后让它在JVM退出时自动关闭。再次鄙视Junit没有在整次测试时期的setup/teardown控制函数。

二是connector.setReuseAddress(false)，在Windows下有个Windows + Sun的connector实现的问题，reuseAddress=true的话，重复启动同一个端口的Jetty不会报错。 所以必须设为false，代价是有时候上一次退出不干净，比如有TIME_WAIT时，会导致不能新的Jetty不能启动。但权衡之下还是设为False。

三是webContext.setClassLoader(Thread.currentThread().getContextClassLoader()); 这是个关于JSP tld的复杂问题。详见[Jsp](JSP)章节。

[返回参考手册](Reference)

