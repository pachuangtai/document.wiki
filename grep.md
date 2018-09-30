+ ## grep

  + 作用是在目录中根据文件内容搜索文件
  + grep Clock \* 查找当前目录下的所有文件中包含Clock的文件，不查找子目录
  + grep -r Clock /data 查找data目录下的所有文件中包含Clock的文件，查找子目录
  + grep -nr Clock \* 查找当前目录下的所有文件中包含Clock的文件，查找子目录，并显示行号
  + --color=auto // 高亮 
  + -c 总条数
  + -r 查找子目录
 
``` 
grep -C 5 foo file  显示file文件中匹配foo字串那行以及上下5行

grep -B 5 foo file  显示foo及前5行

grep -A 5 foo file  显示foo及后5行

grep -r "\"uid\":\"38\"" ./ --color=auto