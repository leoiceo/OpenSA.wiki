**中文指南**
#### 用户管理
* 使用邮箱地址作为登陆名
* 用户权限包含(查看、执行、删除)，管理员拥有最高权限 
* 用户角色用于控制路由访问和菜单

#### 问题集锦
1.  Django Mysql SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED.
```
django.db.utils.ProgrammingError: (1064, "You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED' at line 1")
```
解决办法: setting.py--->DATABASES 添加,建议使用MySQL 5.6+
```
'OPTIONS':{'isolation_level':None}
```