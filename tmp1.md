```
jenkins:landon 170607
Ucenter密码：  qVx0gwdr Xxoo12021 Asdf1234
200: root/bo2WxV8MenjR
grafana :achilles/upR2ALf3M

Host walle1
    HostName worker1.achilles.playcrab-inc.com
    User playcrab

Host walle2
    HostName worker2.achilles.playcrab-inc.com
    User playcrab
    密码:airmud

在线人数: 
    http://sur.playcrab.com/
    achilles/upR2ALf3M
系统监控: 
    http://newzabbix.playcrab.com:3000
    achilles/achilles


scp spurs-protocol-0.0.1-SNAPSHOT.jar playcrab@172.16.42.40:/data/home/user00/playcrab/achilles/backend/spurs-1/lib
scp spurs-0.0.1-SNAPSHOT.jar playcrab@172.16.42.40:/data/home/user00/playcrab/achilles/backend/spurs-1/lib


线上访问mongo和redis
/data/home/user00/playcrab/usr/bin/redis/redis-cli -h 10.9.117.89   -p 41000 -a redis_password 
/data/home/user00/playcrab/usr/mongodb-3.2.0/bin/mongo --host 10.9.117.90 --port 31000 -u 'siteRootAdmin' -p 'mongodb_password' --authenticationDatabase admin

200 mongo redis
/data/home/user00/playcrab/usr/bin/redis/redis-cli -h localhost   -p 41000 -a redis_password 
/data/home/user00/playcrab/usr/mongodb-3.2.0/bin/mongo --host localhost --port 31000 -u 'siteRootAdmin' -p 'mongodb_password' --authenticationDatabase admin
```
```
------------------------------------------------
## maven 跳过测试
+ mvn package -Dmaven.test.skip=true 
+ -DskipTests
+ mvn clean install -Dmaven.test.skip
----------------------------------------------
ll /proc/3333 | grep cwd
---------------------------------------------------------php
php-fpm -c /usr/local/etc/php/7.1/php.ini -y /usr/local/etc/php/7.1/php-fpm.conf
nginx phpstorm php-fpm 
phpstorm  Shift shift 搜索
---------------------------------------------------------php
show dbs
use achilessssd
show collections 
mongo删表：db.players.remove({})

删库
use achilles
db.dropDatabase()
-------------------
linux 系统日志位置:/var/log/messages
-------------------------------
打包顺序
revenant 最后
common 倒数第二
```
--------------------
```
## mtool 导出
  mtl cfg -ot json
  mtl cfg -ot lua
--------------------
## protocol
  命令：protoc --java_out=D:\test  PersonMsg.proto
  D:\test 是输出路径 
  进入PersonMsg.proto当前路径执行 protoc --java_out=D:\test  PersonMsg.proto Java文件会输出到D:\test
--------------------
## exporter
将表格的数据类型抽取为pojo类型 在achilles/configs/exportor/conf中有excelexporter的jar包,使用命令如
java -jar ExporterExcel-0.0.1-SNAPSHOT-jar-with-dependencies.jar ./../../excel ./../pojo/ ./../dataconfig/
java -jar ExporterExcel-0.0.1-SNAPSHOT-jar-with-dependencies.jar ./../../excel(excel路径) ./../pojo/(目标文件夹路径) ./../dataconfig/(目标文件夹路径)
--------------------
### 动态链接库
动态链接库在 unix 下，习惯以 .so 为文件名结尾（通常还以 lib 开头）。而 Windows 下是以 .DLL 为文件后缀。
ios这些 lib 都是dylib格式（如 windows 中的 dll ）
```
-------------------
```
use admin   
db.createUser(   
   {   
     user: "sa",   
     pwd: "sa",   
     roles: [ {role:"userAdminAnyDatabase", db:"admin"} ]   
    /* All build-in Roles        Database User Roles: read|readWrite      数据库用户角色：读|读写      Database Admion Roles: dbAdmin|dbOwner|userAdmin      数据库管理角色：数据库管理员|数据库所有者|用户管理      Cluster Admin Roles: clusterAdmin|clusterManager|clusterMonitor|hostManager      集群管理角色：      Backup and Restoration Roles: backup|restore      All-Database Roles: readAnyDatabase|readWriteAnyDatabase|userAdminAnyDatabase|dbAdminAnyDatabase      所有数据库角色：读所有数据库|读写所有数据库|所有数据库的用户管理员|所有数据库的管理员      Superuser Roles: root */   
   }   
)

--------------------------------------------------
作业形式任务（服务器不需要触发）缺陷 1 由于任务完成与否是客户端判断的 所以不能实时提示任务完成状态 只有在打开界面时候才能显示任务是否完成
2. 只能完成简单类型任务 例如计次 前置后置都无法实现

2 前置后置成就仅用于显示 不影响服务器初始化
------------------------------------------------------------------
Linux在启动一个进程时，系统会在/proc下创建一个以PID命名的文件夹，在该文件夹下会有我们的进程的信息，其中包括一个名为exe的文件即记录了绝对路径，通过ll或ls –l命令即可查看。
ll /proc/PID

--------------------------------
achilles_backend_nb
```

