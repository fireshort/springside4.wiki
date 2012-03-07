##Overview
   [Sonar](http://www.sonarsource.org/) -- an open platform to manage code quality. 是SCM, CI, Issue Tracker和Wiki外，另一个必不可少的项目管理软件，什么maven site，什么Jenkins插件，和它比都弱爆了。

##Changes from Sonar way(2.13.1)
###Whole
* Change all Blocker to Critical

###Checkstyle
* Enable "JavaNCSS", classMaximum from 1500 to 500,fileMaximum from 2000 to 600 
* Enable "Nested For Depth", max from 1 to 3
* Enable "Declaration Order", from Info to Minor
* Enalbe "Javadoc Style", checkEmptyJavadoc=true, from Major to Minor
* Disable "Final Class"
* Change "Visibility Modifier" protectedAllowed=true , from Major to Info
* Change "Magic Number" from Minor to Info

###PMD
* Disable "Avoid Throwing Raw Exception Types"
* Disable "Signature Declare Throws Exception"

###FindBugs
* Disable "Bad practice - Method invoked that should be only be invoked inside a doPrivileged block"
* Disable "Correctness - Field not initialized in constructor"
* Disable "Malicious code vulnerability - May expose internal representation by incorporating reference to mutable object"
* Disable "Malicious code vulnerability - May expose internal representation by returning reference to mutable object"