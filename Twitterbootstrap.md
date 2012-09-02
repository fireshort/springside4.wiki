## Overview
[Twitter Bootstrap官方网站](http://twitter.github.com/bootstrap), 感谢GFW对这个Twitter字样的站点网开一面了, 上面已经有最全的资料, 无需更多文档说明.

##目前在SpringSide中展示的功能：

* 所有Form控件
* 简单美化的Table
* 按钮
* 操作结果提示信息
* icon图标(Quickstart)
* 带下拉菜单的按钮(Quickstart)
* 分页链接(Quickstart)

##集成问题

小郁闷的是form元素的写法比原来冗长了，而且经常强迫换行。

###Spring MVC taglib
checkbox, radiobox的写法更特别，需要<label>元素将<checkbox>元素包住，SpringMVC自带的checkbox taglib不堪使用了。  
在springside-core中，在原来spring form taglib的基础上提供了bscheckboxs与bsraidiobuttons的两个tag。使用方法是在把原来的声明改为如下，详细例子见showcase中的userForm.jsp。

```
<%@ taglib prefix="form" uri="http://www.springside.org.cn/tags/form" %>
```

(注：因为Jetty在Eclipse中运行时扫描tld文件的方式比较特殊，Eclipse中的依赖项目里的tld要拷贝一份到WEB-INF下, 因此showcae里拷了一份form.tld，但只是特例)

###JQuery-Validation
与JQuery-Validation集成时，原来以<label>方式显示出错信息也被换行了，需要将它换成span.
```
		$(document).ready(function() {
			$("#loginForm").validate({
				errorElement: "span"
			});
		});
```

## 过往技术
曾用[BluePrint CSS](BluePrintCSS),之前的技术心得。

[返回参考手册](Reference)