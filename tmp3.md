grep -r "\"uid\":\"38\"" ./ --color=auto

+ pctest ----standalone
+ tmmitest ----minitmtest
+ pjtest------prtest

+ linux 系统日志位置
    + /var/log/messages


操作

快捷键

移到行开头

Control-A

移到行结尾

Control-E

抹掉到行开头

Control-U

抹掉到行结尾

Control-K

--------------------
## mtool
+ ### mtool 导出
    - mtl cfg -ot json
    - mtl cfg -ot lua
    
+ ### mtool 稳定版本
    - 29f572bd15408749cbf51feb56bb23b58bd6dede
-------------------
## protocol
命令：protoc --java_out=D:\test  PersonMsg.proto

D:\test 是输出路径 

进入PersonMsg.proto当前路径执行 protoc --java_out=D:\test  PersonMsg.proto Java文件会输出到D:\test

-----------
### achilles
生成后路径
D:\achilles\configs\protobuf\server\

生成前路径
D:\achilles\configs\protobuf\protobuf
-----------
## exporter

将表格的数据类型抽取为pojo类型 在achilles/configs/exportor/conf中有excelexporter的jar包,使用命令如
---
java -jar ExporterExcel-0.0.1-SNAPSHOT-jar-with-dependencies.jar ./../../excel ./../pojo/ ./../dataconfig/


---
java -jar ExporterExcel-0.0.1-SNAPSHOT-jar-with-dependencies.jar ./../../excel(excel路径) ./../pojo/(目标文件夹路径) ./../dataconfig/(目标文件夹路径)

--------------------------
### 动态链接库

* 动态链接库在 unix 下，习惯以 .so 为文件名结尾（通常还以 lib 开头）。而 Windows 下是以 .DLL 为文件后缀。
* ios这些 lib 都是dylib格式（如 windows 中的 dll ）