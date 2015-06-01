#前言
  本文主要讲述如何解决以下2个问题：

1. 外部数据库依赖问题
         Dao 的运行往往依赖真实的外部数据库(如 mysql )，但在单元测试中，如果直接依赖外部数据库，那么一旦外部数据库的不稳定或者数据不正确，将导致 UT 运行失败。

2. 数据的初始化，以及数据的验证
         测试 dao ，往往需要对每个 test case 做 “操作之前的数据初始化(setup)” 和 “操作之后的数据验证(expected)” 。比如写 PersonDao.update 方法的 test case，我们需要先在 person 表中插入一条用于测试的记录，执行 PersonDao.update 操作后，再验证表里的数据是否被更新。传统的方法是在 test case 之前做 insert 插入测试数据，然后在 PersonDao.update 之后，对更新后的记录 find 出来，最后做 assert 验证。
         
上面的做法是麻烦且不直观的，Yunit 集成了 dbunit ，dbunit 提供了通过 xml 配置的方式，对每个 test case 的 setup 和 expected 可配置相应的 setup.xml 和 expected.xml 文件，在 test case 执行前将自动使用 setup.xml 做数据初始化，执行后自动使用 expected.xml 作结果的验证。这种情况下，test case 的 setup 和 expected 只需要写好 xml 数据文件，而 test case 中只需要简单地调用 PersonDao.update 即可。

###内存数据库的使用

Yunit 集成了 spring-jdbc，spring-jdbc 对内存数据库有很好的支持，使用起来很简单，只需要添加以下配置即可。

在 applicationContext-test.xml 中添加以下配置：
 
    <!-- 使用hsqldb/h2database -->
	<jdbc:embedded-database id="dataSource" type="HSQL"> <!-- type：HSQL是hsqldb，H2是h2database -->
    <jdbc:script location="classpath:schema.sql" /><!-- jdbc:script 的 location 指定内存数据库启动时的初始化脚本，可以包括建表和初始化语句 -->
    <jdbc:script location="classpath:init.sql" /><!-- 此处 schema.sql 是建表语句，init.sql 是初始化数据 -->
	</jdbc:embedded-database>

 
举个例子，在我们的 sample 中，建表语句 schema.sql  内容如下：
 

    CREATE TABLE Person (
	  id int NOT NULL,
	  name varchar(45) NOT NULL,
	  gender char(1) NOT NULL,
	  birth_date date DEFAULT NULL,
	  PRIMARY KEY (id)
	);

 
如此配置之后，当 UT 运行时，Spring 构建applicationContext-test.xml时，即会自动运行内存数据库实例，默认端口是 3306。

###数据的初始化，以及数据的验证

Yunit 集成了 spring-test 和 dbunit，可以通过注解的方式，配置数据初始化和数据验证。
  
  1. @DatabaseSetup注解的含义
   表明该 test case 在执行之前需要做 setup，默认的 setup 文件是按照以下顺序查找的，不断往下查找直到找到文件为止：
       (1)`<packageName>/<class>-<method>-setup.xml`
       (2) `<packageName>/<class>-setup.xml`
       (3) `<packageName>/setup.xml`
       (4) `setup.xml`
       
      使用这个顺序的目的是方便复用相同的 setup。比如我们往往在所有 test case 中都使用一份相同的初始化数据，这个时候只要配置一个 setup.xml 文件即可。 如果不使用默认文件，也可以自己指定文件，比如 @DatabaseSetup("mySetup.xml")

  2. @ExpectedDatabase注解的含义
   表明该 test case 在执行之后需要做数据验证，默认的 expected 文件是按照以下顺序查找的，不断往下查找直到找到文件为止：
      (1)`<packageName>/<class>-<method>-expected.xml`
      (2)` <packageName>/<class>-expected.xml`
      (3) `<packageName>/expected.xml`
      (4) `expected.xml`
     如果不使用默认文件，也可以自己指定文件，比如 @ExpectedDatabase("myExpected.xml")

代码示例：

  以下是 Person.update 的 test case，可以看到在方法体中，只有对 Person.update 本身的调用，而数据初始化( setup )和数据验证( expected )均通过注解 @DatabaseSetup 和 @ExpectedDatabase 实现。
 

    @Test
	@DatabaseSetup
	@ExpectedDatabase
	public void testUpdate() throws Exception {
	    Person person = new Person();
	    person.setId(1);
	    person.setName("name111");//修改了name字段
	    personMapper.updateByPrimaryKeySelective(person);
	}

 
看看数据初始化（setup.xml）的内容示例：
 

    <?xml version="1.0" encoding="UTF-8"?>
	<dataset>
	    <Person id="1" name="name1" gender="m" birth_date="2009-09-09 00:00:00" />
	    <Person id="2" name="name2" gender="m" birth_date="2009-09-09 00:00:00" />
	</dataset>

 
看看数据验证（expected.xml）的内容示例，填写的是期望的经过 update 操作后数据内容：
 

    <?xml version="1.0" encoding="UTF-8"?>
	<dataset>
        <!-- case 中 name 字段被修改了，我们期望name字段变成“name111” -->
        <Person id="1" name="name111" gender="m" birth_date="2009-09-09 00:00:00"/>
        <Person id="2" name="name2" gender="m" birth_date="2009-09-09 00:00:00"/>
	</dataset>
 

 