#Overview
   JMX曾经是一个很吃香的监控/管理协议，那些非Java的应用都要羡慕JavaEE有这样的标准协议。

   但随着时间推移，JMX也显示出一定的局限性，首先它的协议只有Java一族的应用自己能懂，不符合现在平台大混合的潮流。 另外它的使用也依赖于有XWindows的机器启动的JConsole或者某些应用服务器提供的，功能有限的Web界面。

   这时，像MongoDB提供的JSON格式的Restful监控管理接口，给人感觉更加好用。

   幸好，这时候出来一个J，可以把JMX的MBean Restful + JSON 化。
