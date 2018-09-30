------------------------------------------------
studio_output_file
-----------------------------------------------------
Ucenter密码：  qVx0gwdr Xxoo12021 Asdf1234
ssh liuchunyang@board.playcrab-inc.com
root/bo2WxV8MenjR
-----------------------------------------jenkins
username ：landon   
password ：170607
-------------------------------------------------
scp spurs-protocol-0.0.1-SNAPSHOT.jar playcrab@172.16.42.40:/data/home/user00/playcrab/achilles/backend/spurs-1/lib
scp spurs-0.0.1-SNAPSHOT.jar playcrab@172.16.42.40:/data/home/user00/playcrab/achilles/backend/spurs-1/lib
--------------------------------------------------
Linux在启动一个进程时，系统会在/proc下创建一个以PID命名的文件夹，在该文件夹下会有我们的进程的信息，其中包括一个名为exe的文件即记录了绝对路径，通过ll或ls –l命令即可查看。
ll /proc/PID
------------------------------------------------------------------------
mvn clean install -Dmaven.test.skip
---------------------------------------------------------
22008 升品测试
--------------------------------------------------------------------------------------打包顺序
revenant 最后
common 倒数第二
--------------------------------------------------------------------------------------------------------------200 mongo redis
/data/home/user00/playcrab/usr/bin/redis/redis-cli -h localhost   -p 41000 -a redis_password 
/data/home/user00/playcrab/usr/mongodb-3.2.0/bin/mongo --host localhost --port 31000 -u 'siteRootAdmin' -p 'mongodb_password' --authenticationDatabase admin
------------------------------------------------------------------------------------------------reload log:
/home/playcrab/log/reload
/home/playcrab/log/backend
/home/playcrab/log/datacenter
----------------------------------------------------------------------
lsof -i:80
--------------------------------------------------
Makefile
CI 持续集成工具
---------------------------------------------------------php
php-fpm -c /usr/local/etc/php/7.1/php.ini -y /usr/local/etc/php/7.1/php-fpm.conf
nginx phpstorm php-fpm 
phpstorm  Shift shift 搜索
--------------------
show dbs
use achilessssd
show collections 
mongo删表：db.players.remove({})


删库
use achilles
db.dropDatabase()
-------------------
