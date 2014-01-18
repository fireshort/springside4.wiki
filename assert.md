JUnit自己的Assert.assertEquals(String message, String expected, String actual) 是公认的烂API，你很难记住三个参数的位置，所以后来有了Hamcrest改成一个从左到右的读法，assertThat(actual, equalTo(expected)); 但仍然不是很让人满意，所以后来又有了小三Fest Assertion上位，但它后来又不怎么更新了，最后fork了一个[AssertJ](https://github.com/joel-costigliola/assertj-core) 出来，最新的代码是这样写的，

```
import static org.assertj.core.api.Assertions.*;

// common assertions
assertThat(yoda).isInstanceOf(Jedi.class);
assertThat(frodo.getName()).isEqualTo("Frodo");
assertThat(frodo).isNotEqualTo(sauron);
assertThat(frodo).isIn(fellowshipOfTheRing);
assertThat(sauron).isNotIn(fellowshipOfTheRing);

// String specific assertions
assertThat(frodo.getName()).startsWith("Fro").endsWith("do")
                           .isEqualToIgnoringCase("frodo");

// collection specific assertions
assertThat(fellowshipOfTheRing).hasSize(9)
                               .contains(frodo, sam)
                               .doesNotContain(sauron);
// throwable specific assertions
try {
  fellowshipOfTheRing.get(9); 
  failBecauseExceptionWasNotThrown(IndexOutOfBoundsException.class);
} catch (Exception e) {
  assertThat(e).isInstanceOf(IndexOutOfBoundsException.class)
               .hasMessage("Index: 9, Size: 9")
               .hasNoCause();
}

// map specific assertions (One ring and elves ring bearers initialized before)
assertThat(ringBearers).hasSize(4)
                       .contains(entry(Ring.oneRing, frodo), entry(Ring.nenya, galadriel))
                       .doesNotContain(entry(Ring.oneRing, aragorn));
```

可见，新的语法，可以更顺畅的从左往右读，可以连续的测试，而且对各种常见对象都做了封装，包括基本对象，基本类型, Collections, Map, Date, Exception, File，还有扩展模块支持Guva里的collection和Joda-time。

要从Junit的assertEquals()方便的换成assertThat()，重要一点是Eclipse能自动提示你import static org.assertj.core.api.Assertions.*; 在Eclipse 点击 preferences > Java > Editor > Content assist > Favorites > New Type，加入org.assertj.core.api.Assertions，[IntelliJ的方法](https://github.com/joel-costigliola/assertj-core/wiki/Tips-and-tricks#how-to-configure-your-ide-to-directly-get-assertthat-with-code-completion-)类似。

其他小技巧：
* 加入描述的语法是assertThat(myList).as("list should be empty").isEmpty()，as()要写在测试的前面。
* 下一个版本，assertThat()可以简写成BDD风格的then()，更短。
* 有extract函数，用字符串定义需要反射取出的属性/方法，比如遍历一个List，将里面每个对象的属性拿出来assert。
* Date的比较可以忽略时间上一些毫秒级的不同，只要是同一秒，或者相差在一秒内的就算对。
```
assertThat(date1).isEqualToIgnoringSeconds(date2);
assertThat(date1).isInSameSecondWindowAs(date2);
```
* assertThat(oneLineXml).isXmlEqualTo(expectedXml); 忽略XML字符串之间格式化之间的差别，只比较实际内容。


