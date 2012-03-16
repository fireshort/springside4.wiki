##Overview
  [Sonar](http://www.sonarsource.org/) -- an open platform to manage code quality. 是SCM, CI, Issue Tracker和Wiki外，另一个必不可少的项目管理软件.

  什么maven site， 什么Jenkins插件，和它比都弱爆了。

## SpringSide Profile
   SpringSide的Profile在Soanr 2.13.1的Sonar way with Findbugs规则上进行修改。 规则已导出到[support/sonar](https://github.com/springside/springside4/tree/master/support/sonar)目录里。

   为了方便Dashboard显示，所有Blocker的规则都合并到Critical级别。

   下面的修改中，除了标注"必改"的部分，其他都可根据项目需要。

###Checkstyle changes
* Enable "JavaNCSS", classMaximum from 1500 to 500, fileMaximum from 2000 to 600 (必改)
* Enable "Nested For Depth", max from 1 to 3 (必改)
* Enable "Declaration Order", from Info to Minor
* Enable "Modified Control Variable"
* Change "Redundant Throws" allow uncheked=true 
* Change "Visibility Modifier" protectedAllowed=true , from Major to Info (必改)
* Change "Magic Number" from Minor to Info  (必改)
* Disable "Final Class" (必改)

###PMD changes
* Disable "Avoid Throwing Raw Exception Types" (必改)
* Disable "Signature Declare Throws Exception" (必改)

###FindBugs changes
* Disable "Bad practice - Method invoked that should be only be invoked inside a doPrivileged block" (必改)
* Disable "Correctness - Field not initialized in constructor" (必改)
* Disable "Malicious code vulnerability - May expose internal representation by incorporating reference to mutable object"
* Disable "Malicious code vulnerability - May expose internal representation by returning reference to mutable object"