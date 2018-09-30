+ ### 查看端口占用
    1. netstat -nao | findstr "9010"
    
    2. netstat -an | grep 3306
    
    3. lsof -i:80
        + -i参数表示网络链接，:80指明端口号，该命令会同时列出PID，方便kill
    
    ----------------
+ ### 统计连接人数
    
    3. netstat -antp | grep 8888 | grep ESTA |wc -l
        + 统计连接人数
    4. netstat -antp | grep 8888 | grep ESTA
    5. netstat -antp | grep 8888 | grep ESTA | grep -v 124.127.109.130 | wc -l 
        + guo过滤掉公司外网出口ip
    
    