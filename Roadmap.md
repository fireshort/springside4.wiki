### 当前版本
4.1.0的功能与完成状态见[issues系统中的4.1.0 Milestone](https://github.com/springside/springside4/issues?milestone=8&page=1) 

### 高优先级Task
* ZooKeeper演示    
  ZooKeeper + Netflix的[curator封装](https://github.com/Netflix/curator)  
  演示中央共享配置，集群状态管理，Master选举。
* 更好的消息中间件演示     
  ActiveMQ 5.8    
  SpringAMQP + RabbitMQ
* 服务通信框架    
  Restful + Google Protocol Buffers的高性能接口演示。(等待Spring新版自带支持。)    
  Netflix的[Hystrix](https://github.com/Netflix/Hystrix) 控制调用的超时，重试。 
* 服务性能监控    
  Graphite做的图表及数据存储    
  Netflix的[Servo](https://github.com/Netflix/servo)做的数据采集聚合或者DIY。
* 配置服务    
  基于Apache Commons或Netflix的[Archaius](https://github.com/Netflix/archaius)，支持中央配置与本地配置的结合，支持poll/push方式的动态更新。

### 低优先级Task
* Mongodb演示
  性能不太高，兴趣退减。
* Solr(Lucene)演示    
  可惜最近没有项目使用它的新版。
* Data Migration工具Flyway演示    
  先搞清与其他安装部署工具的结合。