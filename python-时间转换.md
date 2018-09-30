## python 时间转换
```bogon:/ playcrab$ python
Python 2.7.10 (default, Jul 15 2017, 17:16:57) 
[GCC 4.2.1 Compatible Apple LLVM 9.0.0 (clang-900.0.31)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> a= "2011-09-28 10:00:00"
>>> import time
>>> time.mktime(time.strptime(a,'%Y-%m-%d %H:%M:%S'))
1317175200.0
>>> x = time.localtime(1317091800.0)
>>> time.strftime('%Y-%m-%d %H:%M:%S',x)
'2011-09-27 10:50:00'
>>> 