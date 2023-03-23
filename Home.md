Welcome to the thinglinks wiki!
# 开卷有益
以下IP【192.168.1.11】根据自己真实的进行修改，密码【youpasswd】根据自己需要修改，端口映射根据自己需要修改，也可以映射原端口。
# docker快速搭建环境
## mysql 5.7
```
# 执行创建一个临时的mysql
docker run --name mysqltemp mysql:5.7
# 将配置文件/etc/mysql/my.cnf，复制出来到/home/mysqliot/my.cnf，如果有错误请百度。
docker cp mysqltemp:/etc/mysql/my.cnf /home/mysqliot
# 删除临时mysql
docker stop mysqltemp
docker rm mysqltemp
# 将数据文件挂载到/home/mysqliot/datadir，将配置文件挂载到/home/mysqliot/my.cnf，
# MYSQL_ROOT_PASSWORD设置密码，账号默认是root。
# 将端口3306映射到3307，
# 比如这个连接字符串
# jdbc:mysql://192.168.1.11:3308/thinglinks?useUnicode=true&characterEncoding=utf8&zeroDateTimeBehavior=convertToNull&useSSL=true&serverTimezone=GMT%2B8
docker run --privileged=true --name iot-mysql --restart=always -p 3307:3306 -v /home/mysqliot/datadir:/var/lib/mysql -v /home/mysqliot/my.cnf:/etc/mysql/my.cnf -e MYSQL_ROOT_PASSWORD=youpasswd -d mysql:5.7
```
## redis
```
# 将数据文件挂载到/home/redisiot/data，将配置文件挂载到/home/redisiot/redis.conf，
# requirepass设置密码。
#   host: 192.168.1.11
#   port: 6380
#   password: youpasswd
docker run -itd --restart=always --name iot-redis -p 6380:6379 -v /home/redisiot/redis.conf:/etc/redis/redis.conf -v /home/redisiot/data:/data redis --requirepass "youpasswd" --bind 0.0.0.0 --appendonly yes
```
# Windows搭建环境
# 配置说明
