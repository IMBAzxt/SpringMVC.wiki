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
