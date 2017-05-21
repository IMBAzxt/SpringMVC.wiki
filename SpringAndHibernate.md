# Spring+Hibernate整合

## 加入Hibernate
1. 新建一个hibernate.cfg.xm文件,netbeans可以直接创建。
![image](https://cloud.githubusercontent.com/assets/9688555/26099142/72cbe386-3a5c-11e7-88d5-e4641f3bdb75.png)

2. 创建POJO类，并生成hibernate.hbm.xml。
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE hibernate-mapping PUBLIC "-//Hibernate/Hibernate Mapping DTD 3.0//EN" "http://hibernate.sourceforge.net/hibernate-mapping-3.0.dtd">
<hibernate-mapping>
    <class name="com.zhengxuetao.springmvc.Users" table="users">
        <id name="id" column="id">
            <generator class="native"/>
        </id>
        <property name="username" column="username"/>
        <property name="password" column="password"/>
        <property name="passwordSalt" column="passwordSalt"/>
    </class>
</hibernate-mapping>
```
## 加入spring
1. 创建spring的配置文件
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:tx="http://www.springframework.org/schema/tx"

       xsi:schemaLocation="
        http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans-4.3.xsd
        http://www.springframework.org/schema/aop
        http://www.springframework.org/schema/aop/spring-aop-4.3.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context-4.3.xsd
        http://www.springframework.org/schema/tx
        http://www.springframework.org/schema/tx/spring-tx.xsd
">
    <!--配置自动扫描的包-->
    <context:component-scan base-package="com.zhengxuetao.springmvc.hbn"/>
    
    <!-- 导入资源文件 -->
    <context:property-placeholder location="classpath:db.properties"/>
    <!-- 配置hibernate数据源 -->
    <bean id="dataSource" class="com.mchange.v2.c3p0.ComboPooledDataSource">
        <property name="user" value="${jdbc.user}"></property>
        <property name="password" value="${jdbc.password}"></property>
        <property name="driverClass" value="${jdbc.driverClass}"></property>
        <property name="jdbcUrl" value="${jdbc.jdbcUrl}"></property>

        <property name="initialPoolSize" value="${jdbc.initPoolSize}"></property>
        <property name="maxPoolSize" value="${jdbc.maxPoolSize}"></property>
    </bean>
    <!-- 配置hibernate的SessionFactory实例，通过Spring提供的LocalSessionFactoryBean进行配置-->
    <bean id="sessionFactory" class="org.springframework.orm.hibernate4.LocalSessionFactoryBean">
        <!-- 配置数据源属性 -->
        <property name="dataSource" ref="dataSource"></property>
        <!-- 配置 hibernate 配置文件位置 -->
        <!--<property name="configLocation" value="classpath:hibernate.cfg.xml"></property>-->
        <property name="hibernateProperties">
            <props>
                <prop key="hibernate.dialect">org.hibernate.dialect.PostgreSQLDialect</prop>
                <prop key="hibernate.show_sql">true</prop>
                <prop key="hibernate.format_sql">true</prop>
                <prop key="hibernate.hbm2ddl.auto">update</prop>
            </props>
        </property>
        <!-- 配置 hibernate 映射文件位置，多个可以使用通配符* -->
        <property name="mappingLocations" value="classpath:hibernate.hbm.xml"></property>
    </bean>
    <!-- 配置 spring的声明式事务 -->
    <!--1. 配置事务管理器-->
    <bean id="transactionManager" class="org.springframework.orm.hibernate4.HibernateTransactionManager">
        <property name="sessionFactory" ref="sessionFactory"></property>
    </bean>
    <!--2. 配置事务属性，需要事务管理器-->
    <tx:advice id="txAdvice" transaction-manager="transactionManager">
        <tx:attributes>
            <tx:method name="get*" read-only="true"></tx:method>
            <tx:method name="*"/>
        </tx:attributes>
    </tx:advice>

    <!--配置事务切点，并把切点和事务属性关联起来-->
    <aop:config>
        <aop:pointcut id="txPointcut" expression="execution(* com.zhengxuetao.springmvc.hbn.*.*(..))"/>
        <aop:advisor advice-ref="txAdvice" pointcut-ref="txPointcut"/>
    </aop:config>

    <!--配置service-->
    <bean id="userService" class="com.zhengxuetao.springmvc.hbn.UserServiceImpl"/>
</beans>
```

2. 编写dao类和service类
dao类
```
@Repository
public class UserDAOImpl implements UserDAO {
    @Override
    public String getUserNameById(int id) {
        String hql = "SELECT a.username FROM Users a WHERE a.id = ?";
        Query query = getSession().createQuery(hql).setInteger(0, id);
        return String.valueOf(query.uniqueResult());
    }
}
```

service 类

```
@Controller
public class UserServiceImpl implements UserService {

    @Autowired
    UserDAO userDAO;

    @Override
    public String getUserNameById(int id) {
        return userDAO.getUserNameById(id);
    }

    @Override
    public void saveUser(Users user) {
        userDAO.saveUser(user);
    }

}
```

3. 编写测试类
```
  @Test
    public void testQuery() {
        ApplicationContext context = new ClassPathXmlApplicationContext("classpath:spring.hbn.xml");
        UserService userService = context.getBean("userService", UserService.class);
        Users user = new Users();
        user.setUsername("张三");
        user.setPassword("111");
        user.setPasswordSalt("222");
        userService.saveUser(user);
        assertEquals(userService.getUserNameById(1), "张三");
    }
```
4. 测试发现数据库中存有该帐号，集合成功。

## 集合SpringMVC