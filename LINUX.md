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

## [awk](https://baike.baidu.com/item/Awk/3794293?fr=aladdin)  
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

___
## 负载均衡策略  

负载均衡用于从“upstream”模块定义的后端服务器列表中选取一台服务器接受用户的请求。一个最基本的upstream模块是这样的，模块内的server是服务器列表：  


    #动态服务器组
    upstream dynamic_zuoyu {
        server localhost:8080;  #tomcat 7.0
        server localhost:8081;  #tomcat 8.0
        server localhost:8082;  #tomcat 8.5
        server localhost:8083;  #tomcat 9.0
    }
 

　　在upstream模块配置完成后，要让指定的访问反向代理到服务器列表：

        #其他页面反向代理到tomcat容器
        location ~ .*$ {
            index index.jsp index.html;
            proxy_pass http://dynamic_zuoyu;
        }

这就是最基本的负载均衡实例，但这不足以满足实际需求；
目前Nginx服务器的upstream模块支持6种方式的分配：

    负载均衡策略
    轮询	默认方式
    weight	权重方式
    ip_hash	依据ip分配方式
    least_conn	最少连接方式
    fair（第三方）	响应时间方式
    url_hash（第三方）	依据URL分配方式

### 轮询
* 最基本的配置方法，上面的例子就是轮询的方式，它是upstream模块默认的负载均衡默认策略。每个请求会按时间顺序逐一分配到不同的后端服务器。

有如下参数：

> fail_timeout	与max_fails结合使用  
> max_fails       设置在fail_timeout参数设置的时间内最大失败次数，如果在这个时间内，所有针对该服务器的请求都失败了，那么认为该服务器会被认为是停机了  
> fail_time	服务器会被认为停机的时间长度,默认为10s  
> backup	        标记该服务器为备用服务器。当主服务器停止时，请求会被发送到它这里  
> down	        标记服务器永久停机了  

在轮询中，如果服务器down掉了，会自动剔除该服务器  
缺省配置就是轮询策略  
此策略适合服务器配置相当，无状态且短平快的服务使用  

## weight
权重方式，在轮询策略的基础上指定轮询的几率。例子如下：

    #动态服务器组
    upstream dynamic_zuoyu {
        server localhost:8080   weight=2;  #tomcat 7.0
        server localhost:8081;  #tomcat 8.0
        server localhost:8082   backup;  #tomcat 8.5
        server localhost:8083   max_fails=3 fail_timeout=20s;  #tomcat 9.0
    }
 
在该例子中，weight参数用于指定轮询几率，weight的默认值为1,；weight的数值与访问比率成正比，比如Tomcat 7.0被访问的几率为其他服务器的两倍  

> 权重越高分配到需要处理的请求越多  
> 此策略可以与least_conn和ip_hash结合使用  
> 此策略比较适合服务器的硬件配置差别比较大的情况  
## ip_hash
指定负载均衡器按照基于客户端IP的分配方式，这个方法确保了相同的客户端的请求一直发送到相同的服务器，以保证session会话。这样每个访客都固定访问一个后端服务器，可以解决session不能跨服务器的问题

    #动态服务器组
    upstream dynamic_zuoyu {
        ip_hash;    #保证每个访客固定访问一个后端服务器
        server localhost:8080   weight=2;  #tomcat 7.0
        server localhost:8081;  #tomcat 8.0
        server localhost:8082;  #tomcat 8.5
        server localhost:8083   max_fails=3 fail_timeout=20s;  #tomcat 9.0
    }

在nginx版本1.3.1之前，不能在ip_hash中使用权重（weight）  
ip_hash不能与backup同时使用  
此策略适合有状态服务，比如session  
当有服务器需要剔除，必须手动down掉  

## least_conn
把请求转发给连接数较少的后端服务器。轮询算法是把请求平均的转发给各个后端，使它们的负载大致相同；但是，有些请求占用的时间很长，会导致其所在的后端负载较高。这种情况下，least_conn这种方式就可以达到更好的负载均衡效果  

    #动态服务器组
    upstream dynamic_zuoyu {
        least_conn;    #把请求转发给连接数较少的后端服务器
        server localhost:8080   weight=2;  #tomcat 7.0
        server localhost:8081;  #tomcat 8.0
        server localhost:8082 backup;  #tomcat 8.5
        server localhost:8083   max_fails=3 fail_timeout=20s;  #tomcat 9.0
    }


此负载均衡策略适合请求处理时间长短不一造成服务器过载的情况  
## 第三方策略  
第三方的负载均衡策略的实现需要安装第三方插件  

## fair  
按照服务器端的响应时间来分配请求，响应时间短的优先分配  

    #动态服务器组
    upstream dynamic_zuoyu {
        server localhost:8080;  #tomcat 7.0
        server localhost:8081;  #tomcat 8.0
        server localhost:8082;  #tomcat 8.5
        server localhost:8083;  #tomcat 9.0
        fair;    #实现响应时间短的优先分配
    }

 
## url_hash
按访问url的hash结果来分配请求，使每个url定向到同一个后端服务器，要配合缓存命中来使用。同一个资源多次请求，可能会到达不同的服务器上，导致不必要的多次下载，缓存命中率不高，以及一些资源时间的浪费。而使用url_hash，可以使得同一个url（也就是同一个资源请求）会到达同一台服务器，一旦缓存住了资源，再此收到请求，就可以从缓存中读取  　

    #动态服务器组
    upstream dynamic_zuoyu {
        hash $request_uri;    #实现每个url定向到同一个后端服务器
        server localhost:8080;  #tomcat 7.0
        server localhost:8081;  #tomcat 8.0
        server localhost:8082;  #tomcat 8.5
        server localhost:8083;  #tomcat 9.0
    }

* backup参数 ，backup 不能和ip_hash一起使用，backup 参数是指当所有非备机都宕机或者不可用的情况下，就只能使用带backup标准的备机  
 
* Nginx默认判断失败节点状态以connect refuse和timeout状态为准，不以HTTP错误状态进行判断失败  
* HTTP只要能返回状态说明该节点还可以正常连接，所以nginx判断其还是存活状态除非添加了proxy_next_upstream指令设置对404、502、503、504、500和time out等错误转到备机处理  
* nginx记录错误数量只记录timeout 、connect refuse、502、500、503、504这6种状态，timeout和connect refuse是永远被记录错误状态，而502、500、503、504只有在配置proxy_next_upstream参数之后nginx才会记录这4种HTTP错误到fails中  

# nginx负载均衡解决session共享问题
##  不使用session，换用cookie  

> session是存放在服务器端的，cookie是存放在客户端的，我们可以把用户访问页面产生的session放到cookie里面，就是以cookie为中转站。你访问web服务器A，产生了session然后把它放到cookie里面，当你的请求被分配到B服务器时，服务器B先判断服务器有没有这个session，如果没有，再去看看客户端的cookie里面有没有这个session，如果也没有，说明session真的不存，如果cookie里面有，就把cookie里面的sessoin同步到服务器B，这样就可以实现session的同步了  

> 说明：这种方法实现起来简单，方便，也不会加大数据库的负担，但是如果客户端把cookie禁掉了的话，那么session就无从同步了，这样会给网站带来损失；cookie的安全性不高，虽然它已经加了密，但是还是可以伪造的  

## session存在数据库（MySQL等）中

> 可以配置将session保存在数据库中，这种方法是把存放session的表和其他数据库表放在一起，如果mysql也做了集群了话，每个mysql节点都要有这张表，并且这张session表的数据表要实时同步。

> 说明：用数据库来同步session，会加大数据库的IO，增加数据库的负担。而且数据库读写速度较慢，不利于session的适时同步。

## session存在memcache或者redis中

> memcache可以做分布式，程序配置文件中设置存储方式为memcache，这样程序自己会建立一个session集群，将session数据存储在memcache中。

> 说明：以这种方式来同步session，不会加大数据库的负担，并且安全性比用cookie大大的提高，把session放到内存里面，比从文件中读取要快很多。但是memcache把内存分成很多种规格的存储块，有块就有大小，这种方式也就决定了，memcache不能完全利用内存，会产生内存碎片，如果存储块不足，还会产生内存溢出。

## nginx中的ip_hash技术

> 能够将某个ip的请求定向到同一台后端，这样一来这个ip下的某个客户端和某个后端就能建立起稳固的session


1.如何查看进程？  
2.如何查看占用cpu最多进程？  
 linux 根据进程名找它的pid  
Linux你用过嘛？Linux的基本命令会吗？查一个进程占用哪些端口用什么命令？Linux上面杀掉所有Java进程的命令？  
linux常用的命令，vi/vim剪切，不了解  
常用的linux命令  
linux上进程间是如何通信的？  
Linux的IO多路复用了解吗？  
Linux下进程的内存布局？  
Linux IO多路复用的机制：select,poll,epoll。三种复用机制的区别与联系？  
Linux常用命令  
10、 Linux与Windows最大的区别  
Linux内存模型  
Linux线程 进程模型  
IO多路复用，select，poll，epoll  
Linux查端口命令（netstat）  
查远程端口开放，并不会（telnet、nmap、netcat）  
如何查看进程  
如何查看进程状态  
什么是僵尸进程、孤儿进程  
Linux了解吧，Linux如何查看端口； netstat -nltp | grep ；  
