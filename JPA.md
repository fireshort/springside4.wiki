使用Spring Data JPA，只要编写接口就够了，CRUD方法啦，分页啦，自动将findByLoginName()的方法定义翻译成适当的QL啦：

```
	public interface UserDao extends PagingAndSortingRepository<User, Long> {
		User findByLoginName(String loginName);
	}
```

使用上很简单，快速浏览一下它的文档就够了

http://static.springsource.org/spring-data/data-jpa/docs/current/reference/html/

只有一个坑爹的地方，如果要为GroupDao扩展方法，会新增一个GroupDaoCustom接口，这时候，实现类的名字要是GroupDaoImpl，而不是GroupDaoCustomImpl。

另外，除了智能地翻译连Less,Not,And,Or都支持的方法名，它当然也可以直接用@Query在方法上标注查询语句。