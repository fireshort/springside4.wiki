##Overview
在Service接口(SOAP/REST)，一般会使用JSR303 BeanValidator (Hibernate Validator实现)进行验证。

而在Web页面，一般会使用JQuery Validate实现客户端认证，因为对用户体验比较友好。

如果可能存在恶意用户，会绕过校验的js直接发送Post请求，则需要Spring MVC与Hibernate Validator结合的服务端认证，另外有些规则可能JQuery Validate未提供，且不容易用js来添加。 如果开发时间足够，还可以两者同时使用。

##Details
* Hibernate Bean Validator, 见[Hibernate Bean Validator](https://github.com/springside/springside4/wiki/HibernateValidator)章节.

* JQuery Validation Plugin, 见[JQuery Validation Plugin](https://github.com/springside/springside4/wiki/JQueryValidatePlugin)章节.

* SpringMVC + Hibernate Validator，见 [SpringMVC](https://github.com/springside/springside4/wiki/springmvc)章节.

[返回参考手册](https://github.com/springside/springside4/wiki/Reference)