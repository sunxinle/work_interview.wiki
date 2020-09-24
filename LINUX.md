进程命令：
Linux 系统中我们可以使用 ps 命令查看进程  

# ps 命令介绍  
ps(process status) 命令是 Linux 下最常用的进程查看工具，使用该命令可以确定哪些进程正在运行和运行的状态、进程是否结束、进程有没有僵尸、哪些进程占用了过多的资源等等  

> 注意：ps 命令工具显示的是进程的瞬间状态，并不是动态连续显示，如果想对进程状态进行实时监控应该用 top 命令  

##  执行任何不加选项的 ps 命令

    [root@VM_81_181_centos ~]# ps
    PID   TTY        TIME    CMD
    22402 pts/1    00:00:00  bash
    22447 pts/1    00:00:00  ps

直接执行不加任何选项的 ps 命令时，则只显示当前用户会话中打开的进程。第一行为列表标题，包含基本四个字段，各个字段的含义描述如下：

       PID：表示该进程的唯一 ID 号
       TTY 或 TT：启动进程的终端名。表示该进程在哪个终端上运行。不是从终端启动的进程或与终端机无关的进程则显示为 
       TIME：该进程使用 CPU 的累计时间
       CMD：该进程所运行的命令

## 使用标准语法 (Unix 风格) 查看各个进程  
![](https://github.com/sunxinle/work_interview/blob/master/linux_img/ps1.png)  
选项：

      -e：显示系统内所有进程的信息。与 -A 选项功能相同  
      -f：使用完整 (full) 的格式显示进程信息，如果只有 ps -e 则输出进程信息的格式和只使用 ps 一样  
      各字段含义如下：
      UID：启动该进程的用户的 ID 号
      PPID：代表该进程的父进程的 ID 号
      C：进程的 CPU 处理器利用率
      STIME/START：表示进程的启动时间

> 注意：也可以使用 ps -eF 命令查看系统内的所有进程信息，输出的进程信息比使用 ps -ef 多三个信息分别是：SZ，RSS，PSR  

##  使用 BSD 语法查看系统上的进程信息
*  显示当前终端下的所有信息  
![](https://github.com/sunxinle/work_interview/blob/master/linux_img/ps2.png)  
         a：显示当前终端下的所有进程信息，包含其他用户的进程信息。和 x 选项结合使用可以显示系统中所有进程的信息
         x：显示当前用户在所有终端下的进程信息

**字段描述：**

**STAT：表示进程的当前状态**

    R：running，运行或可运行状态（在运行队列中）。正在运行或准备运行的进程   
    S：interruptable sleeping，可中断睡眠（等待事件完成）。正在睡眠的进程  
    D：uninterruptable sleeping，不可中断的睡眠进程（通常为IO）  
    T：stopped，停止或被追踪的进程。由作业控制信号停止  
    Z：zombie，失败终止的（“僵死”）进程  
    s：session leader，会话层状态。代表的父进程 
    N：低优先级进程 
    <：高优先级进程 
    +：前台进程。在前台进程组中 
    l：多线程进程。


* 以面向用户的格式显示当前终端下的所有信息
![](https://github.com/sunxinle/work_interview/blob/master/linux_img/ps3.png)  
       
    u：使用以用户为主的格式输出进程信息

**字段描述：**

       USER：启动该进程的用户帐号名称

       %CPU：表示进程的 CPU 占用率

       %MEM：表示进程的内存占用率

       VSZ：表示进程虚拟内存的大小，以 KB 为单位

##  排序
        当使用 aux 选项查看进程的 CPU 或内存使用量来筛选，从而方便找出占用资源最多的进程，但是默认情况下不排序，在这里我们可以使用 --sort 命令选项排序，例如：
![](https://github.com/sunxinle/work_interview/blob/master/linux_img/ps4.png)         

* ps aux --sort=%mem 或 ps aux --sort %mem 这两条命令是一样的，也可以使用 ps aux --sort=+%mem 或 ps aux --sort +%mem，%mem 前面默认有一个加号 + ，加不加上结果都是一样的，都表示升序排序，如果想要降序排序并且看到字段标题可以在 %mem 前面加上减号 -，如下所示：
![](https://github.com/sunxinle/work_interview/blob/master/linux_img/ps5.png)  

##  根据特定条件过滤

在这里介绍一下和 grep 命令结合使用
仅仅显示一个名为 sshd 的进程信息 
![](https://github.com/sunxinle/work_interview/blob/master/linux_img/ps6.png)

***

## linux权限格式为  
-rwx rwx rwx  
权限格式分为三组，每组3个字母，其中  

第一组为所有者权限，  
第二组为同组用户权限   
第三组为其他用户权限  
r:表示读取，w:表示写入，x:表示执行  
权限同样可以使用二进制数字表示，三位一组，每组可转化为十进制  

例如：-rwx rwx rwx ——> -111 111 111  ——> -777  
设置更改权限使用chmod：  
如 chmod+755或chmod+777  
而umask与chmod相反，chmod是赋予权限，umask是去除某些权限：  

文件的默认访问权限为 -rw-rw-rw- （666），创建目录的默认权限 drwxrwxrwx （777）  
减去umask的位就是结果的权限  
若umask为244，对于新建文件，权限 666-244得到422  

___
## [grep&&正则表达式](https://www.cnblogs.com/flyor/p/6411140.html)

___
## [netstat](https://www.jb51.net/article/98140.htm)

___

## [awk](https://www.jb51.net/article/98140.htm)  
## [具体命令](https://segmentfault.com/a/1190000020178452?utm_source=tag-newest)
awk去掉重复的模式如下    
`!a[]++`  
`其中表示整行，表示第一列，表示第二列...`



文件如下：

    [root@localhost cc]# cat 1.txt
    adc 1 2
    a d a
    a 3 adf
    a d b
    a 3 adf

1、去重第一列重复的行

    [root@localhost cc]# cat test.txt |awk '!a[$1]++{print}'
    adc 1 2
    a d a

取重复的行第一行输出

2、去重以第一列和第二列重复的行

    [root@localhost cc]# cat test.txt |awk '!a[$1" "$2]++{print}'
    adc 1 2
    a d a
    a 3 adf

3、去除重复的行

    [root@localhost cc]# cat test.txt |awk '!a[$0]++{print}'
    adc 1 2
    a d a
    a 3 adf
    a d b

4、只显示重复行

    [root@localhost cc]# cat 2.txt |awk 'a[$0]++{print}'
    a 3 adf  
 

5. 对第一列和第二列进行去重，并打印显示不重复记录

    cat test_awk.txt | awk '!a[$1" "$2]++{print}'
 
6. 对第一列去重，并记录不重复行数

    cat test_awk.txt | awk '!a[$1]++' | wc -l
 

7. 对最后一列去重，并记录不重复行数

     cat test_awk.txt | awk '!a[$NF]++' | wc -l
