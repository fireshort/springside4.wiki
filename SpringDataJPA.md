[Spring Data JPA](http://www.springsource.org/spring-data/jpa)在JPA上又做了一层封装，只要编写接口就够了，不用写一行实现代码，CRUD方法啦，分页啦，自动将findByLoginName()的方法定义翻译成适当的QL啦都由它包了：

```java
	public interface UserDao extends PagingAndSortingRepository<User, Long> {
		User findByLoginName(String loginName);
	}
```

使用上很简单，快速浏览一下下面的资料就够了。 

智能地翻译连LessThan, GreaterThan, Like, In, OrderBy, Not,And,Or都支持的方法名变成相应的JQL是它的一大卖点，比如下面的接口函数

```java
   User findByLoginNameOrEmail(String loginName, String email);
```

```sql
    select user from User user where user.loginName=? or email =?
```

更厉害的是嵌套的属性也能翻译

```java
   Task findByUserId(Long id)
```

```sql
   select task from Task task where task.user.id=?
```

它当然也可以直接用@Query在方法上标注复杂的查询语句。

如果要执行批量更新/删除语句，同样基于@Query编写。

```java
 @Modifying 
 @Query("update AccountInfo a set a.salary = ?1 where a.salary < ?2") 
 public int increaseSalary(int after, int before);
```

预先封装好的分页与排序功能也是一大卖点，只要在接口定义时多丢一个Pageable或Sort参数就可以了，在Quickstart中有分页与排序的详细演示

```java
Page<Task> findByUserId(Long id, Pageable pageRequest);
```



只有一个坑爹的地方，如果要为UserDao扩展方法(而不是接口)，要新增一个UserDaoCustom接口，这时候，实现类的名字必须是UserDaoImpl，而不是UserDaoCustomImpl。

###资料
* [官方文档](http://static.springsource.org/spring-data/data-jpa/docs/current/reference/html/)
* [使用 Spring Data JPA 简化 JPA 开发](http://www.ibm.com/developerworks/cn/opensource/os-cn-spring-jpa/index.html) IBM DW上很好的中文版教程.

