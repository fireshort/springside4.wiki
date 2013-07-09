### 当前版本
4.1.0的功能与完成状态见[issues系统中的4.1.0 Milestone](https://github.com/springside/springside4/issues?milestone=8&page=1) 

### 高优先级Task
* 更好的消息中间件演示     
  升级ActiveMQ 5.8。(4.2版)   
  Spring AMQP + RabbitMQ
* 服务通信框架    
  Restful + Google Protocol Buffers的高性能接口演示。(等待Spring新版自带支持。)    
  Netflix Hystrix 控制失败与超时。(4.1版)
* 服务性能监控    
  Graphite做的图表及数据存储。(4.2版)    
  Netflix的[Servo](https://github.com/Netflix/servo)做的数据采集聚合。(4.2版)
* 配置服务    
  基于Apache Commons或Netflix的[Archaius](https://github.com/Netflix/archaius)，支持中央配置与本地配置的结合，支持poll/push方式的动态更新。(4.2版)
* ZooKeeper演示    
  ZooKeeper + Netflix的[curator封装](https://github.com/Netflix/curator)  
  演示中央共享配置，集群状态管理，Master选举。
* GUI 改进    
  更多的bootstrap使用展示。

### 低优先级Task
* Mongodb演示
* Solr(Lucene)/ElectSearch演示    
  可惜最近没有项目使用它的新版。