#### 进入redis客户端
* ./redis-cli -h 120.92.58.142 -p 6379-a hqhl

#### 慢查询
* CONFIG GET slowlog-log-slower-than  (10000us,Redis中的执行单位是微秒，相当于10ms）
* CONFIG GET slowlog-max-len  （最多存储128条慢日志，应该是默认的吧？）
* SLOWLOG LEN   (128, 靠，存满了）

#### del
* del w3ckey