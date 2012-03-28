##Overview
缓存有几种模式，按需求灵活采用。
* 一种是简单的JVM内ConcurrentHashMap，而Guava的CacheBuilder还加入了LRU的最大元素限制，超时等一系列功能。
* 一种是Ehcache这种JVM内的正式缓存实现，有更丰富的功能，而且支持集群。
* 一种是Memcached这种中央式缓存了，优点是无限的扩展能力，缺点是有远程调用。
* 还有一种是Memcached，NOSQL兴起前，Java世界的Data Grid曾经也很吃香，比如Spring收购的GemFire，Oracle那个天价的Coherence，JBoss替代JBossCache的Infinispan 还有Hazelcast，不过暂时没有太多研究。

##Details
* Guava CacheBuilder, 见[Guava Cache](GuavaCache).
* Ehcache, 见[Ehcache](Ehcache).
* Memcached, 见[Memcached](Memcached).