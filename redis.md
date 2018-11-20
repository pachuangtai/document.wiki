#### 进入redis客户端
* ./redis-cli -h 120.92.58.142 -p 6379-a hqhl

#### 慢查询
* CONFIG GET slowlog-log-slower-than  (10000us,Redis中的执行单位是微秒，相当于10ms）
* CONFIG GET slowlog-max-len  （最多存储128条慢日志，应该是默认的吧？）
* SLOWLOG LEN   (128, 靠，存满了）
* SLOWLOG GET (慢查询日志)

#### del
* del w3ckey
* 批量删除 redis-cli -a password keys “keyname*” | xargs -a password redis-cli del

#### 调研
* pipeLine

#### scan
* scan 0 从0开始迭代 每次返回当前游标 默认每次迭代数量为10