## 资料
* [\<The Little Redis Book\>](http://openmymind.net/2012/1/23/The-Little-Redis-Book/) 最好的简短入门书，可以先于一切文档先看，免费版，会时常更新。
* [Redis 命令中文版] (http://redis.readthedocs.org/en/latest/)
* \<Redis Cookbook\> (O'Reilly Media, 2011)
* \<Redis in Action\> MEAP版，只有放出来的第一章。
* [作者的微博] (http://antirez.com/)

## 性能/容量
* 速度太快了，用光了带宽也测不出极限。如果是本地socket直连，incr可以去到很吓人的几十万的TPS。
* 如果设置了最大内存，当最大内存到达时，对设置了expire time的进行LRU清除，否则就报错，只支持get操作，不支持set操作
* 原来的VM(将Value放到磁盘，Key仍然放在内存)已经不支持了。

## 高可用性
* 关闭服务器  ./redis-cli shutdown 或者 kill，都会graceful shutdown，保证写RDB文件以及将AOF文件fsync到磁盘，不会丢失任何数据。 如果是Ctrl+C，或者kill -9，就会丢失数据。
* RDB文件，整个内存的压缩Snapshot，可以配置持久化的触发条件。 在重启时，能快速载入。但非正常关机时会丢失更多未写入的数据。RDB在写入过程中，会先写到临时文件再Rename，所以外部程序对RDB文件的备份和拷贝是十分安全的。
* AOF文件，一般配置成每秒调用一次fsync将数据写到磁盘，坏处非正常关机时，可能会丢1秒的数据。 如果设为fsync always，性能只剩几百TPS，不用考虑。如果使用了AOF，重启时只会从AOF载入数据。如果AOF文件过大时，会另外有一条线程来将文件重写， 每条记录只保留一条最后的值。
* 是否应该只使用AOF文件？即使同时使用两者，但服务器重启只会找AOF文件。那要不要只使用AOF呢？作者建议不要，因为RDB更适合用于备份数据库，快速重启，而且不会有AOF可能潜在的bug，留着作为一个万一的手段。
* Master-Slave复制。可以在conf文件配置，命令行参数制定以及执行SLAVEOF指令的形式设置Slave，一旦执行SlaveOF，会先删除slave的全部数据，执行一次全同步，然后再增量同步。测试表明同步的延时非常小。



