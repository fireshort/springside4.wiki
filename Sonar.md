##Overview
   [Sonar](http://www.sonarsource.org/) -- an open platform to manage code quality. 是SCM, CI, Issue Tracker,Wiki外，另一个必不可少的项目管理软件，什么maven site，什么Jenkins插件，和它比都弱爆了。

##Changes from Sonar way
###Whole
* Change all Blocker to Critical

###Checkstyle
* Disable "Final Class"
* Disable "Visibility Modifier"
* Change "Magic Number" from Minor to Info

(另有不少值得添加的规则，稍后补上)

###PMD
* Disable "Avoid Throwing Raw Exception Types"
* Disable "Signature Declare Throws Exception"

###FindBugs
* Disable "Bad practice - Method invoked that should be only be invoked inside a doPrivileged block"
* Disable "Correctness - Field not initialized in constructor"
* Disable "Malicious code vulnerability - May expose internal representation by incorporating reference to mutable object"
* Disable "Malicious code vulnerability - May expose internal representation by returning reference to mutable object"