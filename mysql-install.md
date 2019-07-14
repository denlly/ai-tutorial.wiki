以root或sudo身份登录
> yum install mysql

停止 mysql server
> sudo service mysqld stop

登录设置mysql服务器
> sudo systemctl set-environment MYSQLD_OPTS="--skip-grant-tables"

启动Mysql database server
> sudo service mysqld start