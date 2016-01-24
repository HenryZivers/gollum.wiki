## MySQL重置root密码

停止MySQL服务
```
service mysql stop
```

以安全模式启动MySQL并忽略grant tables
```
# 用&使服务在后台运行
mysqld_safe --skip-grant-tables &
```

用root账户以无密码方式进入MySQL，更新root密码
```
mysql -u root mysql
> UPDATE user SET Password = PASSWORD('your_password') WHERE USER = 'root';
> FLUSH PRIVILEGES;
> \q
bye
```

重启MySQL
```
service mysql restart
```