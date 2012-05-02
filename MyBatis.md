##Overview
[Mybatis](http://code.google.com/p/mybatis/)比之于Spring JDBC的三大优势：  

* 一可以联合查询多个表然后把结果转换为复杂对象，如Order->OrderItem->Product。  見[官方中文文档result map](http://www.mybatis.org/core/zh/sqlmap-xml.html#Result_Maps)
* 二是复杂SQL可以定义于XML文件，可自由换行缩进，且支持一些语法，简化SQL的拼装, 見 [官方中文文档dynamic sql](http://www.mybatis.org/core/zh/dynamic-sql.html)
* 三還是在XML裡，可以根據不同的數據庫，定義不同語法的SQL，見 [官方中文文档dynamic sql](http://www.mybatis.org/core/zh/dynamic-sql.html)的末尾

因为都有了中文的手册了，所以不再详细讲述。 mini-service演示了基本的Mybatis+Spring的使用场景，AccountMapper.xml演示了很多小技巧，并且做了一个算是非常复杂的对象转换演示:Department有一个经理，有一堆雇员。

[返回参考手册](Reference)

