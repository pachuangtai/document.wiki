+ ### 查看端口占用
    1. netstat -nao | findstr "9010"
    
    2. netstat -an | grep 3306
    
    ----------------
+ ### 统计连接人数
    
    3. netstat -antp | grep 8888 | grep ESTA |wc -l
        + 统计连接人数
    4. netstat -antp | grep 8888 | grep ESTA
    5. netstat -antp | grep 8888 | grep ESTA | grep -v 124.127.109.130 | wc -l 
        + guo过滤掉公司外网出口ip
    
    