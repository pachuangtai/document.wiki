+ #### 客服反馈线上玩家卡常规操作

  1. ssh 200
  2. top (1/P/M)
  3. jps
  4. jinfo pid
  5. jstat –gcutil pid
  6. jmap –heap pid/jmap –histo pid
  7. top –Hp pid(nid)
  8. printf 0x%x tid // 转化为16进制
  9. jstack pid | grep nid -A 10 // -A 向下10行  jstack 22519 | grep 0x5823 -A 5

---------------------
+ #### 190108 
    1. free -g //memory
    2. jstat -gcutil 12332
    3. jstat -gc 123333
    4. jps -v //虚拟机参数
