一、Nginx配置文件
1.1 Nginx配置文件结构
![conf结构](https://img-blog.csdnimg.cn/8005f99a1dbc45d6961aae3dd310ea7c.png)
```
（1） 全局块

（2） events块

（3） http块
```
1.2 Nginx基本结构示例
```
worker_processes 1;                           # 全局块 工作进程数 一般为 number of CPU 或 2 * CPUnum

events {                                      # events块
    worker_conections 1024;                      
}

http {
    include              mime.types; 
    default_type         application/octet-stream
    sendfile             on;
    keepalive_timeout    65;
    location {

    }
    server {

    }
}
```
## 1.3 Nginx的Conf中各个块的功能介绍
```
全局块：  nginx服务整体运行的配置指令； （Nginx运行的用户、组、生成的WorkerProcess数、进程PID存放路径、日志存放路径和类型、引入配置文件）

events块：nginx服务与客户端的网络配置； （对WorkerProcess下的网络连接是否进行序列化、是否允许接受多个网络连接、选取哪种事件驱动模型、每个WorkerProcess支持的最大连接数）

http块： （1） http全局块   文件引入、MIME-TYPE定义、日志自定义、连接超时时间、单链接的请求数上限等

         （2） server块    功能：虚拟主机，每个server就是一个虚拟主机，从client看每个server就是一台独立的硬件主机

                           每个server块可以有（a）自己独立的server全局块  （b）多个location块

         （3） location块  功能：（a）对nginx收到的形如servername/uri字符串，也就是对虚拟主机的名称（IP别名）之前的字符串进行匹配，对特定请求（GET、POST等）处理

                                （b）地址重定向 、数据缓存、应答控制等

                                （c）三方模块的配置

解释：为什么不是server包含http而是http包含server呢？         
```
# 二、conf文件的各个块的详细配置
## 2.1 events配置
```
use 用户名 组名;                               # 配置Nginx服务的用户 用户组             （常见）

worker_processes 8;                           # 工作进程数 通常设为CPU数量或2倍CPU数量  （常见）

进程PID 存放路径;                              # 指定进程的存放路径

worker_rlimit_nofile 204800;                  # 每个进程所能打开的最大文件数量 通常与 ulimit -n的数量保持一致

use epoll;                                    # IO多路复用Linux采用 FreeBSD采用kqueue Window不设置该选项
```
## 2.2 http中的配置
```
-------------------------------------------------------------Log相关的配置-----------------------------------------------------------------------
# log_format指令设置了日志格式

log_format main '$remote_addr - $remote_user [$time_local] "$request" '         # 通常状态值的http log 
 
                '$status $body_bytes_sent "$http_referer" '
 
                '"$http_user_agent" "$http_x_forwarded_for"';
 
log_format log404 '$status [$time_local] $remote_addr $host$request_uri $sent_http_location'; # 404 http log日志格式设置
 
$remote_addr与$http_x_forwarded_for用以记录客户端的ip地址；
 
$remote_user：用来记录客户端用户名称；
 
$time_local： 用来记录访问时间与时区；
 
$request： 用来记录请求的url与http协议；
 
$status： 用来记录请求状态；成功是200，
 
$body_bytes_sent ：记录发送给客户端文件主体内容大小；
 
$http_referer：用来记录从那个页面链接访问过来的；
 
$http_user_agent：记录客户浏览器的相关信息；
 

# 需要用access_log指令指定日志文件的存放路径

access_log  logs/host.access.log  main;
 
access_log  logs/host.access.404.log  log404;
-------------------------------------------------------------Log相关的配置-----------------------------------------------------------------------

------------------------------------------------------------------------------http全局设置----------------------------------------------------------------
include mime.types;                                                             # 设定mime类型,类型由mime.type文件定义
 
default_type application/octet-stream;                                          # 这两行是http的默认写法

server_names_hash_bucket_size 128;            # 保存服务器名字(服务器名字由server_names_hash_max_size和server_names_hash_bucket_size共同控制)
############################################################################################
参数hash bucket size总是等于hash表的大小，并且是一路处理器缓存大小的倍数。

在减少了在内存中的存取次数后，使在处理器中加速查找hash表键值成为可能。

如果hash bucket size等于一路处理器缓存的大小，那么在查找键的时候，最坏的情况下在内存中查找的次数为2。

第一次是确定存储单元的地址，第二次是在存储单元中查找键 值。

因此，如果Nginx给出需要增大hash max size 或 hash bucket size的提示，那么首要的是增大前一个参数的大小.
############################################################################################
worker_connections 204800;                    # 每个进程连接最大进程数 Nginx连接数 = worker_processes * worker_connections;

keepalive_timeout 60;                         # keepalive超时时间 TCP连接的保活时长

client_header_buffer_size 4k;                 # 客户端请求的header buffer size, 通常和系统分页size一致(header size)

large_client_header_buffers 8 128k;           # 相较于上面参数client_header_buffer_size而言的，针对client的请求header太大，用此large buff读header(larger header size)

client_body_buffer_size 512k;                 # 该值必须设置的比较大（小于 < img.size或 video.size()），上传一个pic或video会出错（body size）

client_max_body_size 300M                     # 设定通过nginx上传文件的最大size（body maxsize）

sendfile on;                                  # 支持零拷贝 默认off，为了磁盘和网络IO的处理速度，降低uptime

tcp_nopush on;                                # 仅当sendfile on有效，允许socket的TCP_CORK的选项
------------------------------------------------------------------------------http全局设置----------------------------------------------------------------

-----------------------------------------------------------------------------代理服务器设置---------------------------------------------------------------
proxy_intercept_errors on;                    # 表示使nginx阻止HTTP应答代码为400或者更高的应答

proxy_connect_timeout 90;                     # 后端服务器连接的超时时间_发起握手等候响应超时时间 
 
proxy_read_timeout 180;                       # 连接成功后_等候后端服务器响应时间_其实已经进入后端的排队之中等候处理（也可以说是后端服务器处理请求的时间）
 
proxy_send_timeout 180;                       # 后端服务器数据回传时间_就是在规定时间之内后端服务器必须传完所有的数据
 
proxy_buffer_size 256k;                       # 设置从被代理服务器读取的第一部分应答的缓冲区大小，通常情况下这部分应答中包含一个小的应答头，

                                                默认情况下这个值的大小为指令proxy_buffers中指定的一个缓冲区的大小，不过可以将其设置为更小

proxy_buffers 4 256k;                         # 设置用于读取应答（来自被代理服务器）的缓冲区数目和大小，默认情况也为分页大小，根据操作系统的不同可能是4k或者8k
  
proxy_busy_buffers_size 256k;
 
proxy_temp_file_write_size 256k;              # 设置在写入proxy_temp_path时数据的大小，预防一个工作进程在传递文件时阻塞太长

  
# proxy_temp_path和proxy_cache_path指定的路径必须在同一分区

proxy_temp_path /data0/proxy_temp_dir;

# 设置内存缓存空间大小为200MB，1天没有被访问的内容自动清除，硬盘缓存空间大小为30GB。 

proxy_cache_path /data0/proxy_cache_dir levels=1:2 keys_zone=cache_one:200m inactive=1d max_size=30g;
-----------------------------------------------------------------------------代理服务器设置---------------------------------------------------------------
--------------------------------------------------------------------------------缓冲设置------------------------------------------------------------------

open_file_cache max = 65535 inactive = 60s;   # 给打开的文件指定缓存，默认disable, max指定缓存数量，通常和打开的文件数一致，inactive指经过60s没被请求则删除缓存 

open_file_cache_valid  80s;                   # 检查缓存有效信息（频率）

open_file_cache_min_uses 1;                   # open_file_cache指令中的inactive参数时间内文件最少使用次数，若在60s，使用超过1次，则fd一直存在缓存中，若不满足则删除

open_file_cache_errors on;                    # enable cache


open_file_cache_errors on;                    # enable搜索一个文件是记录cache错误 (使用字段:http, server, location )

open_file_cache_min_uses 1；                  # 在open_file_cache指令无效的参数中一定的时间范围内可以使用的最小文件数

open_file_cache_valid 60s;                    # 何时需要检查open_file_cache中缓存项目的有效信息
--------------------------------------------------------------------------------缓冲设置------------------------------------------------------------------
```
# 三、conf文件是如何被解析
