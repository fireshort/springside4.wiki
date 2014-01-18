##1. Mockito##
[Mockito](http://code.google.com/p/mockito/) 有着比EasyMock更优雅的API。

[官方最完整的文档](http://docs.mockito.googlecode.com/hg/latest/org/mockito/Mockito.html)。

与EasyMock比，它分开了设定返回值的stub语句与验证mock被调用过的verify函数，两者不再连在一起，不再需要那种记录，然后replay()的语句，而是需要分别独立编写。

使用示例见quickstart中的AccoutServiceTest. 当然，Mockito的基本原理还是用cglib生成子类.

###创建Mock对象
原始写法：
```java
public class AccountManagerTest {
    private AccountManager accountManager ;
    private UserDao mockedUserDao;
    
    public void setUp(){
        mockedDao = Mockito.mock(UserDao.class);
        accountManager = new AccountManager();
        accountManager.setUserDao(mockedUserDao);
    }
```

更优雅的写法：
```java
public class AccountManagerTest {
    @@InjectMocks 
    private AccountManager accountManager;
    @Mock
    private UserDao mockedUserDao;
    
    public void setUp(){
        MockitoAnnotations.initMocks(this);
    }
```

###stub函数

```java
Mockito.when(mockedList.get(Mockito.anyInt())).thenReturn("element");
```

如果你懒，不写任何stub设定，所有mock调用都返回Null。没返回值函数的更加根本不用写stub。
参数的模糊匹配很多时候很有用, 注意只要一个参数用了模糊匹配，所有参数都要用匹配语法，如果还有某个参数想精确控制就用eq().
```java
Mockito.verify(mock).someMethod(Mockito.anyInt(), Mockito.eq("second parameter"));
```

如果要设定没返回值函数抛异常，不再需要easyMock那种奇怪的expectLastCall了，直接写.
```java
Mockito.doThrow(new RuntimeException()).when(mock).clear();
```

Stub的最高级境界之一，使用Answer接口，计算输入参数来决定返回值

```java
when(mock.someMethod(anyString())).thenAnswer(new Answer() {
      Object answer(InvocationOnMock invocation) {
	        Object[] args = invocation.getArguments();
	        return "called with arguments: " + args;
	    }
	});
	 
	System.out.println(mock.someMethod("foo"));
```

Stub的最高级境界之二，spy 真实Object，只stub其中部分的方法，其他方法继续真实的跑。
```java
List list = new LinkedList();
List spy = Mockito.spy(list);
	 
//optionally, you can stub out some methods:
when(spy.size()).thenReturn(100);
//using the spy calls *real* methods
spy.add("one");
```


###verfiy函数:

简单的校验
```java
Mockito.verify(mockUserDao).delete(2L);
```

如果要确认mock的方法没有被执行过
```java
Mockito.verify(mockUserDao, Mockito.never()).delete(1L);
```
verify的最高境界之一，使用capture()把输入参数记下来再慢慢判断。

```java
ArgumentCaptor<Person> argument = ArgumentCaptor.forClass(Person.class);
verify(mock).doSomething(argument.capture());
assertEquals("John", argument.getValue().getName());
```

##2. PowerMock
Mockito对构造函数， 静态方法和final方法是无解的，此时需要JMockit或PowerMock来救场。因为JMockit是另一套mock API体系，而PowerMock的功能比较纯粹，只负责解决static,final的问题，而API与Mockito/EasyMock是兼容的，所以选了它。

与Mockito结合的[完整示例](http://code.google.com/p/powermock/wiki/MockitoUsage13)

在SpringSide里的使用示例见spring-test中的WebDriverFactoryTest，对构造函数进行了Mock.

有个问题是PowerMock一般用PowerMockRunner来激活， 那些Spring applicationContext aware(见下)的测试也有自己的Runner. 这个时 候，就要用PowerMock的JunitRule，见 http://code.google.com/p/powermock/wiki/PowerMockRule 。
