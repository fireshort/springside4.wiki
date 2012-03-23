#JQuery Validate Plugin

Official Site : http://bassistance.de/jquery-plugins/jquery-plugin-validation

JQuery Validate Plugin有两种用法:

##简单模式

在input框中的Class属性里加上标签即可。在mini-web的login.jsp中就是这种模式

```javascript
<script>
	$(document).ready(function() {
		$("#loginForm").validate();
	});
</script>
<form id="loginForm">
    <input type="text"  name="username" class="required"/>
</form>
```

##复杂模式
在validate()函数中写设定，在mini-web的userForm.jsp中就是这种模式：

```javascript
<script>
	$(document).ready(function() {
		$("#inputForm").validate({
			rules: {
				loginName: {
					required: true,
					remote: "${ctx}/account/user/checkLoginName"
					},
				name: "required",
				password: {
					required: true,
					minlength:3
				},
				passwordConfirm: {
					equalTo:"#password"
				},
				email:"email",
					groupList:"required"
				},
			messages: {
				loginName: {
					remote: "User Name Exists"
				},
				passwordConfirm: {
					equalTo: "Input the same password as above"
				}
			},
			errorContainer: "#messageBox",
			errorPlacement: function(error, element) {
				if ( element.is(":checkbox") )
					error.appendTo ( element.parent().next() );
					else
					error.insertAfter( element );
				}
			});
		});
</script>
```

* rules： 演示了各种的规则，最有趣的是remote规则，会发出Ajax请求校验用户名是否已存在。返回结果如果是"false"文本就是失败。

* messages: 在默认的出错信息外，定义自己的自定义出错信息。

* errorContainer: 定义一个总的出错提示信息box，你可以在页面里预先定义一个"输入值有误，请先更正"之类的提示框，先把它hide起来，到了真正有错误发生时，就会显示出来。错误被改正后又会自动隐藏掉。

* errorPlacement: 默认会在出错的元素后面append一个出错信息框，但像checkbox这种情况，则需要放到一个更高的地方。



###CSS控制
出错时，默认会把input框的class设为error，然后插入一个class为error的<span>，可根据需要进行样式控制。


[返回参考手册](https://github.com/springside/springside4/wiki/Reference)