# 一、 如何学习Nginx？
## 1.1 Nginx的学习路线
```
1. nginx如何配置conf文件

2. nginx的模块如何开发？ （handler模块、filter模块、upstream模块）

3. nginx的源码如何切入？ （多进程网络模型实现、http状态机实现、多进程网络共享数据如何加锁）

4. nginx的基础组件？（线程池、内存池、原子操作、共享内存及数据结构[string、list、hash、array]）
```
## 1.2 Nginx的主要作用和应用场景
![图例](https://img-blog.csdnimg.cn/b0c74c239f2548029888e34b6427d452.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3NoYWl4aW54aW4=,size_16,color_FFFFFF,t_70#pic_center)
```
作用： 客户端IO连接----Nginx监听的端口----为每一个IO创建一个进程-----分析处理HTTPIO连接------转发------server

应用场景：主要目的是做网关（基本所有网站server都是Nginx 如淘宝、网易、京东等）

网关意义：网络数据的出口（结合网络七层模型看网关 物理层--->数据链路层--->IP层--->传输层--->应用层）

         （1）物理层不涉及网关的概念 物理层的数据通过触发硬中断以DMA方式直接copy到数据链路层

         （2）数据链路层网关----->交换机

         （3）IP层的网关-------->路由器

         （4）应用层网关------->Nginx 

Nginx作为应用层网关解释： 一个company有上前台PC，但只有一个公网IP，Nginx就工作在这个公网IP的PC上，对外通过交换机或路由器进行访问外界，对外界暴露的也只有公司公网IP，

其余的PC机也是通过公网IP的Nginx将任务转发出去;
```
## 1.3 Nginx大体设计框架见上图
```
(1) 主进程 Master Process功能
  
         (a) 与外界通信

         (b) 管理Worker Process （解析配置文件、数据结构初始化、模块的注册配置、信号处理、网络监听生成、WorkerProcess生成和管理）

(2) 工作进程 Worker Process功能  （由主进程生成），WorkerProcess包含了各种各样的模块，WorkerProcess生命周期：与主进程的生命周期一致

         （a）进程初始化

         （b）模块调用

         （c）请求处理

         （d）转发数据给后端server

(3) 缓存功能：将历史数据缓存到本地，Nginx启动后，会自动开启专门进程对本地缓存建立Index，保证对缓存文件的快速访问、响应
 
          （a）提高访问速度

          （b）加快响应
```
## 1.4 Nginx的WorkerProcess的模块介绍
```
Nginx模块命名格式：ngx_模块名称_mdoule

模块分类： （1） 核心模块

          （2） 标准HTTP模块

          （3） 可选HTTP模块

          （4） 邮件服务模块

          （5） 第三方模块

（1） 核心模块功能 （a） 主体功能： 进程管理、权限控制、错误日志记录、配置解析 （b）响应请求事件必须功能包括 事件驱动机制、正则表达式解析

      ngx_core_moudle

      ngx_events_moudle

（2） 标准HTTP模块默认都会被编译进Nginx中， 配置时添加 --without-XXX参数则不参与编译

      ngx_http_mdoule                                      配置端口、URI分析、服务器响应错误处理、别名控制等HTTP核心事务

      ngx_http_access_mdoule                               基于IP地址访问控制（enable/disable）

      ngx_http_auth_basic_mdoule                           基于HTTP的身份认证

      ngx_http_header_filter_mdoule                        HTTP响应头

      ngx_http_upstream_mdoule                             负载均衡

（3） 可选HTTP模块默认不会被编译进Nginx中， 配置时添加 --with-XXX参数则参与编译

      ngx_http_mp4_mdoule                                  支持将H.264/AAC编码的多媒体信息按照流文件传输（.mp4/.m4v/.m4a格式）

      ngx_http_mdoule                                      支持flash

（4） 邮件服务模块，默认不会编译

      ngx_mail_pop3_moudle                                 支持POP3协议

      ngx_mail_imap_moudle                                 支持IMAP协议

      ngx_mail_smtp_moudle                                 支持SMTP协议

（5） 自定义扩展模块

      echo_nginx_module                                    支持在Nginx配置文件中使用echo、sleep、time及exec等Shell命令

      rds_json_nginx_module                                支持Json数据的处理

      lua_nginx_module                                     支持lua脚本语言
```
## 1.5 对Web请求处理方式
```
(1)  多进程方式   1请求1进程，连接断开，子进程就结束；    并发量大，服务器性能差

(2)  多线程方式   1请求1线程，性能可以但要处理线程同步、死锁等多线程问题

(3)  异步方式： Nginx采用的异步非阻塞的方式，预先创建主进程和多个WorkProcess,每个工作进程都采用异步非阻塞的方式
```
## 1.6 事件驱动模型
```
事件驱动模型构成： （1）事件收集器    （2）事件分发器       （3）事件处理器

事件收集器： 将以下三种事件类型collect在一起
            
             （a）用户行为： 鼠标事件、键盘事件、...

             （b）硬件行为： 时钟事件、中断事件、...

             （c）软件行为： OS事件、应用程序事件、...

事件分发器： 将事件收集器手机事件发送给目标对象

事件处理器： 存储一系列的目标对象，对事件分发器的事件进行处理

事件驱动模型编程思路：  

（1） 1请求1进程，编码简单，创建进程开销大，服务器性能差

（2） 1请求1线程，性能高，但编程要处理线程同步、死锁问题

（3）IO多路复用的方式： Nginx采用事件驱动模型，除了支持poll、epoll、select外还支持rtsig模型、kqueue模型、eventport模型、dev/poll模型（将事件放在一个待处理列表）
```
# 二、 Nginx安装
## 2.1 Nginx安装所依赖的工具套件
```
Nginx本身的安装包: https://nginx.org/en/download.html                    # 查找对应的安装包 Linux对应的pgp格式

Nginx依赖的语言包： C开发套件 cmake Makefile gcc g++都需要

Nginx依赖的工具包：openssl（用来支持https协议） pcre（支持正则表达式） zlib（编码压缩）

wget https://nginx.org/download/nginx-1.22.1.tar.gz        # Nginx源码包

yum install -y openssl openssl-dev

yum install -y pcre pcre-dev

wget http://www.zlib.net/zlib-1.2.11.tar.gz                # 数据压缩   然后 tar -zxvf  zlib-1.2.11.tar.gz -->make && make install


```
## 2.2 源码编译的步骤
```
(1) 以cmake方式编译的源码步骤

    mkdir build

    cd build
 
    cmake ..

(2) 以Makefile方式编译源码的步骤

    ./config  [可以加选项]               # 有配置文件的

    make

    make install
```
## 2.3 Nginx启动
```
nginx可执行程序编译好的位置： /usr/local/nginx/sbin/nginx

单纯启动nginx:                ./nginx

加载配置启动nginx:            ./nginx  -c conf/nginx.conf

停止、重启、重新加载、优雅退出: ./nginx -s stop[restart reload quit]
```