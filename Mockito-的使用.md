# Mockito 的使用
## 一  参考文档

https://github.com/mockito/mockito

https://github.com/mockito/mockito/wiki

http://mockito.github.io/mockito/docs/current/org/mockito/Mockito.html

http://code.google.com/p/mockito/

## 二 使用介绍

1. maven依赖

mockito 已经在 yunit 中依赖，所以无需自己添加依赖。

不过如果你不使用 yunit，也可以自己添加依赖：

`<dependency>
   <groupId>org.mockito</groupId>
   <artifactId>mockito-core</artifactId>
   <version>1.10.7</version>
</dependency>`

2 代码示例

本示例的场景是：对PersonService做单元测试，PersonService依赖了PersonDao，因此对PersonDao进行mock。

mock的使用步骤：

(1) 对需要 mock 的 dao 进行声明，加上 @mock 注解后，Mockito 将自动生成 PersonDao 的 mock 对象

@Mock

PersonDao personDao;

(2) 由于 PersonService 依赖 PersonDao，我们让 mock 后的 PersonDao 自动注入到 PersonService 中

@InjectMocks

PersonService personService;

(3) 初始化 mock

// mock的初始化

MockitoAnnotations.initMocks(this);

(4) 在 ut 中使用 mock，对 dao 的具体方法进行 mock

Mockito.when(this.personDao.selectByPrimaryKey(Mockito.anyInt())).thenReturn(person);
   
  mock 的其他功能，可详细参考 Mockito 类。
 
具体示例代码如下：

`/**
 * 本示例的场景是：PersonService依赖了dao(PersonDao)，因此对PersonService的单元测试，可以将PersonMapper进行mock。
 *
 */
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(locations = { "classpath:applicationContext-test.xml" })
@TestExecutionListeners({ DependencyInjectionTestExecutionListener.class })
public class PersonServiceTest {
    /*
     * 注解@Mock和@InjectMocks的说明：
     *
     * @Mock修饰的personMapper实例，将会被自动注入到被@InjectMocks修饰的personService实例中，需要保证 PersonSeriveImpl有PersonMapper的setter方法
     */
    @Mock
    PersonDao personDao;
    @InjectMocks
    @Autowired
    PersonService personService;
    @Before
    public void setup() {
        // mock的初始化
        MockitoAnnotations.initMocks(this);
    }
    /**
     * 演示mock功能：mock方法返回值
     */
    @Test
    public void testGet1() {
        // PersonService.get() 方法会调用 PersonMapper.selectByPrimaryKey() 方法
        // 因此需要对 PersonMapper.selectByPrimaryKey() 进行mock
        Person person = new Person();
        person.setName("test");
Mockito.when(this.personDao.selectByPrimaryKey(Mockito.anyInt())).thenReturn(person);
        // personService.get(1)方法返回上一步mock的结果
        Assert.assertEquals(this.personService.get(1).getName(), "test");
    }
    /**
     * 演示mock功能：同一个方法多次调用返回不同的结果
     */
    @Test
    public void testGet2() {
        Person person = new Person();
        person.setName("test");

        // 使用多次thenReturn可以实现：第一次调用返回person，第二次返回null   Mockito.when(this.personDao.selectByPrimaryKey(Mockito.anyInt())).thenReturn(null).thenReturn(person);

        // 调用2次，验证上述的mock
        Assert.assertNull(this.personService.get(1));
        Assert.assertEquals(this.personService.get(1).getName(), "test");
    }
 
    /**
     * 演示mock功能：未被mock的方法将返回默认值
     */
    @Test
    public void testGet3() {
        Person person = new Person();
        person.setName("test");
 Mockito.when(this.personDao.selectByPrimaryKey(Mockito.anyInt())).thenReturn(person).thenReturn(null);// 使用多次thenReturn可以实现：第一次调用返回person，第二次返回null
 
        // 以下代码只是为了告诉大家：mock对象会覆盖整个被mock的对象，因此没有mock的方法(countByExample),只能返回默认值0。
        PersonExample example = new PersonExample();
        Assert.assertTrue(this.personDao.countByExample(example) == 0);
    }
}`