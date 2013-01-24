## 资料
* [\<The Little Redis Book\>](http://openmymind.net/2012/1/23/The-Little-Redis-Book/) 最好的简短入门书，可以先于一切文档先看，免费版，会时常更新。
* [Redis 命令中文版] (http://redis.readthedocs.org/en/latest/)
* \<Redis Cookbook\> (O'Reilly Media, 2011)
* \<Redis in Action\> MEAP版，只有放出来的第一章。
* [作者的微博] (http://antirez.com/)
* [NoSQL Fan里的Redis分类] (http://blog.nosqlfan.com/topics/redis)

## 性能/容量
* 速度太快了，用光了带宽也测不出极限。如果是本地socket直连，incr可以去到很吓人的几十万的TPS。
* 一定要设置最大内存，否则会使用Swap，写RDB时的速度慢得你想死。
* 当最大内存到达时，按照Policy进行处理， 默认policy为volatile-lru， 对设置了expire time的key进行LRU清除(不是按expired time的配置)。如果沒有數據設置了expire time或者policy为noeviction，则直接报错，但此时系统仍支持get之类的读操作。 另外还有policy几种算法，比如volatile-ttl 按最接近expire time的，allkeys-lru 对所有key都按LRU。
* 原来的VM(将Value放到磁盘，Key仍然放在内存)已经不支持了。

## 持久化
* RDB文件，整个内存的压缩Snapshot，可以配置持久化的触发条件。 在重启时，能快速载入。但非正常关机时会丢失更多未写入的数据。RDB在写入过程中，会先写到临时文件再Rename，所以外部程序对RDB文件的备份和拷贝是十分安全的。
* AOF文件，一般配置成每秒调用一次fsync将数据写到磁盘，坏处非正常关机时，可能会丢1秒的数据。 如果设为fsync always，性能只剩几百TPS，不用考虑。如果使用了AOF，重启时只会从AOF载入数据。AOF文件过大时，会另外有一条线程来将文件重写， 每条记录只保留一条最后的值。
* 是否应该只使用AOF文件？即使同时使用两者，但服务器重启只会找AOF文件。那要不要只使用AOF呢？作者建议不要，因为RDB更适合用于备份数据库，快速重启，而且不会有AOF可能潜在的bug，留着作为一个万一的手段。
* 关闭服务器  ./redis-cli shutdown 或者 kill，都会graceful shutdown，保证写RDB文件以及将AOF文件fsync到磁盘，不会丢失任何数据。 如果是Ctrl+C，或者kill -9，就会丢失数据。
* 在普通服务器上，退出时写一个1G的RDB文件大约16秒，启动时，载入一个2G的AOF文件大约20秒。
* bgsave 可触发rdb存盘 和 bgrewriteaof可触发aof重写。

## 复制
* Master-Slave复制。可以在conf文件配置，命令行参数制定以及执行SLAVEOF指令的形式设置Slave。
* 当前版本，一旦执行SlaveOF， 会先删除slave的全部数据，执行一次全同步，接收一个RDB格式的数据。然后再增量同步，增量同步时，Master作为一个普通的client连入slave，并将写操作转发给slave，没有特殊的同步协议。作者在2.8版本中将支持PSYNC部分同步。
* 测试表明同步延时非常小。

## Redis-sentinel
是另一组独立运行的节点。 每秒钟对master及slave执行ping，redis-server节点要应答pong. 如果某一台Sentinel在30秒内(可配置)得不到master的应答，会认为master处于sdown状态(主观)，如果多于quonum台sentinel都这样认为，就会认为master是odown了(客观)会从slave中选出一个来提升为master (slaveof none)，并让其他slave指向它(slaveof new master)。

配置文件，只需要指定masters的地址(支持sharding，可多个)，多少秒没回应认为是主观down，多少个sentinel都 ping不通认为是客观down。

负责迁移到sentinel，还会执行配置文件里的脚本进行一些附加的动作，比如让旧 master起来后作为slave指向新的master。

当sentiel重启时，如果它的配置文件里master的地址没变，那它仍然会去找old master，然后被redirect到新的master。如果old master还没起来，或者old master没把自己变成slave，悲剧就可能发生。



