+ ### 查看端口占用
    1. netstat -nao | findstr "6666"
    
    2. netstat -an | grep 6666
    
    ----------------
+ ### 统计连接人数
    
    3. netstat -antp | grep 6666 | grep ESTA |wc -l
        + 统计连接人数
    4. netstat -antp | grep 6666 | grep ESTA
    5. netstat -antp | grep 6666 | grep ESTA | grep -v 133.133.133.133 | wc -l 
        + guo过滤掉公司外网出口ip
    
    