## jmap

+ #### jmap -heap pid

  + -heap 打印heap的概要信息，GC使用的算法，heap的配置及wise heap的使用情况.

    ​

+ #### jmap –histo pid

  + -histo[:live] 打印每个class的实例数目,内存占用,类全名信息. VM的内部类名字开头会加上前缀”*”. 如果live子参数加上后,只统计活的对象数量. 