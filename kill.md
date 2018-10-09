### kill -l 列出所有旌旗灯号名称

 * HUP     1    终端断线
 * INT     2    中断（同 Ctrl + C）
 * QUIT    3    退出（同 Ctrl + ）
 * TERM    15    终止
 * KILL    9    强迫终止
 * CONT    18    持续（与STOP相反， fg/bg号令）
 * STOP    19    暂停（同 Ctrl + Z）

-------------------------------------
#### kill -15 <pid> = kill -TERM <pid>
程序结束(terminate)信号, 与KILL不同的是该信号可以被阻塞和处理。通常用来要求程序自己正常退出，
shell命令kill缺省产生这个信号。如果进程终止不了，我们才会尝试KILL

------------------------------------
#### kill -9 <pid> = kill -KILL <pid>
强迫杀掉指定过程，无前提终止指定过程。
