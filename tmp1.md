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
------------------------------------------------
## maven 跳过测试
+ mvn package -Dmaven.test.skip=true 
+ -DskipTests

---------------------------------------------
jenkins
- username ：landon 
- password ：170607

Asdf1234

studio_output_file
-----------------------------------------------------
29f572bd15408749cbf51feb56bb23b58bd6dede
---------------------------------------------
任务装备锻造加的是装备强化
锻造（task）=精炼（code）=强化（ui）----点强化按钮发精炼协议
强化（task）=强化（code）=锻造(ui) ----点锻造按钮发强化协议
--------------------------------------------------
作业形式任务（服务器不需要触发）缺陷 1 由于任务完成与否是客户端判断的 所以不能实时提示任务完成状态 只有在打开界面时候才能显示任务是否完成
2. 只能完成简单类型任务 例如计次 前置后置都无法实现

------------------------------------------------------------------
Ucenter密码：  qVx0gwdr Xxoo12021 Asdf1234

ssh liuchunyang@board.playcrab-inc.com

root/bo2WxV8MenjR

-------------------------------

scp spurs-protocol-0.0.1-SNAPSHOT.jar playcrab@172.16.42.40:/data/home/user00/playcrab/achilles/backend/spurs-1/lib
scp spurs-0.0.1-SNAPSHOT.jar playcrab@172.16.42.40:/data/home/user00/playcrab/achilles/backend/spurs-1/lib


--策划服务器
scp spurs-protocol-0.0.1-SNAPSHOT.jar playcrab@172.16.42.40:/data/home/user00/playcrab/achilles/backend/spurs-product/lib
scp spurs-0.0.1-SNAPSHOT.jar playcrab@172.16.42.40:/data/home/user00/playcrab/achilles/backend/spurs-product/lib

sh shutdown.sh

----------------------------------
Linux在启动一个进程时，系统会在/proc下创建一个以PID命名的文件夹，在该文件夹下会有我们的进程的信息，其中包括一个名为exe的文件即记录了绝对路径，通过ll或ls –l命令即可查看。

ll /proc/PID

-----------------------------------------------------------
 2 前置后置成就仅用于显示 不影响服务器初始化
----------------------------------------------
mvn clean install -Dmaven.test.skip
----------------------------
jps 
ll /proc/3333 | grep cwd
-------------------------------
/data/home/user00/playcrab/usr/bin/redis/redis-cli -p 41000 -a 'redis_password'
----------------------
22008 升品测试

---------------------------------------
-----------------
guide close

----------------
打包顺序
revenant 最后
common 倒数第二

---------------------------
线上访问mongo和redis
/data/home/user00/playcrab/usr/bin/redis/redis-cli -h 10.9.117.89   -p 41000 -a redis_password 
/data/home/user00/playcrab/usr/mongodb-3.2.0/bin/mongo --host 10.9.117.90 --port 31000 -u 'siteRootAdmin' -p 'mongodb_password' --authenticationDatabase admin

200 mongo redis
/data/home/user00/playcrab/usr/bin/redis/redis-cli -h localhost   -p 41000 -a redis_password 
/data/home/user00/playcrab/usr/mongodb-3.2.0/bin/mongo --host localhost --port 31000 -u 'siteRootAdmin' -p 'mongodb_password' --authenticationDatabase admin
---------

------------------------------
/data/home/user00/playcrab/achilles/version/backend/pre-release.180130.01
------------------------------
reload log:
/home/playcrab/log/reload
/home/playcrab/log/backend
/home/playcrab/log/datacenter
---------------------------
lsof -i:80
----------------------
grep NullPointerException std.2018-02-03.log  -C 15 --color=auto
-------
jenkins
username ：landon
password ：170607

Makefile
CI 持续集成工具
--------

php-fpm -c /usr/local/etc/php/7.1/php.ini -y /usr/local/etc/php/7.1/php-fpm.conf

nginx phpstorm php-fpm 

Shift shift sou suo

--------------------
mongo删表
db.players.remove({})
```

