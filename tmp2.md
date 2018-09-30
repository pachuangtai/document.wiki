```
jenkins:landon 170607
Ucenter密码：  qVx0gwdr Xxoo12021 Asdf1234
200: root/bo2WxV8MenjR

scp spurs-protocol-0.0.1-SNAPSHOT.jar playcrab@172.16.42.40:/data/home/user00/playcrab/achilles/backend/spurs-1/lib
scp spurs-0.0.1-SNAPSHOT.jar playcrab@172.16.42.40:/data/home/user00/playcrab/achilles/backend/spurs-1/lib


线上访问mongo和redis
/data/home/user00/playcrab/usr/bin/redis/redis-cli -h 10.9.117.89   -p 41000 -a redis_password 
/data/home/user00/playcrab/usr/mongodb-3.2.0/bin/mongo --host 10.9.117.90 --port 31000 -u 'siteRootAdmin' -p 'mongodb_password' --authenticationDatabase admin

200 mongo redis
/data/home/user00/playcrab/usr/bin/redis/redis-cli -h localhost   -p 41000 -a redis_password 
/data/home/user00/playcrab/usr/mongodb-3.2.0/bin/mongo --host localhost --port 31000 -u 'siteRootAdmin' -p 'mongodb_password' --authenticationDatabase admin

