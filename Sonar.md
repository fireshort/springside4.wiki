##Changes from Sonar way
###Whole
* Change all Blocker to Critical

###Checkstyle
* Disable "Final Class"
* Change "Visibility Modifier" add protectedAllowed
* Change "Magic Number" from Minor to Info

###PMD
* Disable "Avoid Throwing Raw Exception Types"
* Disable "Signature Declare Throws Exception"

###FindBugs
* Disable "Bad practice - Method invoked that should be only be invoked inside a doPrivileged block"
* Disable "Correctness - Field not initialized in constructor"
* Disable "Malicious code vulnerability - May expose internal representation by incorporating reference to mutable object"
* Disable "Malicious code vulnerability - May expose internal representation by returning reference to mutable object"
