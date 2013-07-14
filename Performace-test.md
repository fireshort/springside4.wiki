## Overview
Sytem Test其实包含了性能测试, 过载测试 , 稳定性测试等，因为可以使用同一套环境/工具/脚本，所以一块讨论。

我心目中完美的测试工具是这样的：
* 既可以做Client，也可以做外部Sever模拟器。
* 良好的支持Http/SOAP/REST，也容易扩展到其他协议如SIP，Diameter。
* 性能要好。
* 脚本可动态修改，不需要编译打包的过程。
* 脚本最好能重用项目中的java类库。

可惜没有完美的方案：
* Client端随大流用JMeter
* Sever模拟器端开始尝试用Node.js，见[Node.js](nodejs)

## SpringSide-Test中的Benchmark框架
有时候需要编写代码压测某样东西的性能，需要多线程的起停，等待控制，需要打印进度和结果。springside-test封装了一个主体基类，一个任务基类，在showcase中的redis各种demo都是基于这个框架。

[返回参考手册](Reference)