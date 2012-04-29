#Email,Excel
##Email
Spring Mail对JavaEE的Mail API做了很好的封装，在showcase项目演示了普通Email，带附件的Email，用Freemarker模板批量生成Html格式的群发邮件等等。

在开发测试环境中，使用[GreenMail](http://www.icegreen.com/greenmail/)模拟Smtp Server，在springside extension中封装了一个与Spring集成的MailServerSimulator，在localhost的3025端口启动一个Smtp Server，并将GreenMail对象注入到Spring的Context中。 具体使用
见showcase中的applicationContext-email.xml 和 MailServiceTest.java.

##Excel
Apache POI是唯一选择，在showcase项目中ExcelExportController(Excel生成, 冻结/合并单元格, 单元格字体/边框/颜色, 单元格数值格式/公式等特性)和ExcelExportControllerTest(Excel读取)已做了足够演示。

[返回参考手册](https://github.com/springside/springside4/wiki/Reference)