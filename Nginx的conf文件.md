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

         （3） location块  功能：（a）对URL进行匹配

                                （b）对URL进行重定向、对URL设置proxy、负载均衡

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
## 2.3 server中负载【负载均衡】
### 2.3.1 负载方式分类
```
(1) 轮询（默认）： 每个请求【按时间顺序逐一分配】到不同的后端服务器;       （若server down能自动剔除）

(2) 负载均衡：     设定【请求次数weight】, 指定轮询几率;                 (若 server 1 weight 2; server 2 weight 3; req到达前2次访问server1，后3次访server2)

(3) ip_hash:      【请求按IP】进行Hash函数映射到后端server，这种可以解决session问题

(4) fair(三方):   【按后端server响应时间】将请求映射到后端server，响应时间短优先分配

(5) url_hash(三方)：【请求按URL】进行Hash函数映射到后端server，后端server若为缓冲服务器时非常有效（Redis）
```
### 2.3.2 不同负载方式的配置
```
----------------------------------------轮询（默认）---------------------------------
upstream bakend {
    server 192.168.0.14;
    server 192.168.0.15; 
}
----------------------------------------轮询（默认）---------------------------------

-----------------------------------------负载均衡------------------------------------
upstream bakend { 
    server 192.168.0.14 weight=15;            # 对每一个server设置weight
    server 192.168.0.15 weight=10;
}
-----------------------------------------负载均衡------------------------------------

-----------------------------------------ip_hash-------------------------------------
upstream bakend { 
    server 192.168.0.14:88; 
    server 192.168.0.15:80; 
    ip_hash;                                  # 设置按IP进行hash映射
}
-----------------------------------------ip_hash-------------------------------------

----------------------------------------url_hash-------------------------------------
upstream backend { 
    server 192.168.0.14:3128;                           
    server 192.168.0.15:3128;
    hash $request_uri;                        # $request_uri为nginx内置的变量
    hash_method crc32;                        # hash算法crc32 
}
----------------------------------------url_hash-------------------------------------

------------------------------------------fair---------------------------------------
upstream bakend {
    server 192.168.0.14;
    server 192.168.0.15;
    fair;
}
------------------------------------------fair---------------------------------------

特殊情况解释：
server 192.168.0.14:9090 down;                     # 表示当前server即192.168.0.14暂时不参与负载

server 192.168.0.14:9090 backup;                   # 表示当前server即192.168.0.14当所有的非backup机器、down机器忙的时候，才会请求backup，这台机器压力是最轻的

server 192.168.0.14:9090 max_fails 3;              # 允许请求失败的次数默认为1.当超过最大次数时，返回proxy_next_upstream模块定义的错误

server 192.168.0.14:9090 fail_timeout 60s;         # max_fails次失败后，暂停的时间
```
### 2.3.3 负载均衡
```
负载均衡最常见的形式

upstream bakend { 
    server 192.168.0.14 weight=15;            # 对每一个server设置weight
    server 192.168.0.15 weight=10;
}

proxy_pass http://backend/;                   # 对负载均衡的server进行设置代理服务器的端口或套接字，以及URL
upstream bakend { 
    server 192.168.0.14 weight=15;            # 对每一个server设置weight
    server 192.168.0.15 weight=10;
}

nginx支持设置多组负载均衡，用来给不用的server来使用

client_body_in_file_only on;                  # client post过来的数据记录到文件中用来做debug

client_body_temp_path 自定义路径;              # 设置记录文件的目录 可以设置最多3层目录
```
### 2.3.4 反向代理
```
我访问服务器；

代理我： 正向代理（VPN 访问外网跳转）

代理服务器： 反向代理（我访问Nginx， Nginx将数据在传给真正的server）
```
## 2.4 location块
```
// 设置重定向
location @fetch {
    access_log /data/logs/image.log log404;
    rewrite ^(.*)$ http://211.151.188.190:8080/face.jpg redirect; 
}

// 设置代理
location /image { 
   if ($http_user_agent ~* "xnp") { 
       rewrite ^(.*)$ http://211.151.188.190:8080/face.jpg redirect; 
   }
 
   proxy_pass http://img_relay$request_uri;                                 # 设置被代理服务器的端口或套接字，以及URL
   proxy_set_header Host $host;                                             # 以下三行固定写法 目的是将代理服务器收到的用户的信息传到真实服务器上
   proxy_set_header X-Real-IP $remote_addr;
   proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  
   error_page 404 502 = @fetch; 
}
```
## 2.5 server实例
```
-------------------------------------示例1------------------------------------------
server 
{     
    listen 80;
     
    server_name ******.com;
     
    # access_log /usr/local/nginx/logs/access_log main;
     
    location / {     
        rewrite ^(.*)$ http://www.******.com/;     
    }
     
    #设定查看Nginx状态的地址
    location /NginxStatus {     
        stub_status on;         
        access_log on;         
        auth_basic "NginxStatus";         
        auth_basic_user_file conf/htpasswd;     
    }

    #禁止访问.htxxx文件
    location ~ /\.ht {
        deny all; 
    }
}
-------------------------------------示例2------------------------------------------
server     
{
     
    listen 80;
     
    server_name *.***img.com;          
     
    location ~* \.(mp3|exe)$ {
    
        proxy_pass http://img_relay$request_uri;
         
        proxy_set_header Host $host;
         
        proxy_set_header X-Real-IP $remote_addr;
         
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;    
    }
     
    location / {
    
        if ($http_user_agent ~* "xnp") {         
            rewrite ^(.*)$ http://i1.***img.com/help/noimg.gif;         
        }
     
        proxy_pass http://img_relay$request_uri;
         
        proxy_set_header Host $host;
         
        proxy_set_header X-Real-IP $remote_addr;
         
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
         
        #error_page 404 http://i1.***img.com/help/noimg.gif;
         
        error_page 404 = @fetch;     
    }
     
    #access_log off;
     
    location @fetch {
    
        access_log /data/logs/baijiaqi.log log404;
     
        rewrite ^(.*)$ http://i1.***img.com/help/noimg.gif redirect;    
    }
     
}
```
## 2.6 Nginx的conf文件中变量
```
Ngx_http_core_module中支持的变量
$http_user_agent                agent

$http_cookie                    cookie

$args                           此变量与请求行中的参数相等
 
$content_length                 等于请求行的“Content_Length”的值。
 
$content_type                   等同与请求头部的”Content_Type”的值
 
$document_root                  等同于当前请求的root指令指定的值
 
$document_uri                   与$uri一样
 
$host                           与请求头部中“Host”行指定的值或是request到达的server的名字（没有Host行）一样
 
$limit_rate                     允许限制的连接速率
 
$request_method                 等同于request的method，通常是“GET”或“POST”
 
$remote_addr                    客户端ip
 
$remote_port                    客户端port
 
$remote_user                    等同于用户名，由ngx_http_auth_basic_module认证
 
$request_filename               当前请求的文件的路径名，由root或alias和URI request组合而成
 
$request_body_file
 
$request_uri                    含有参数的完整的初始URI
 
$query_string                   与$args一样
 
$sheeme http模式（http,https）   尽在要求是评估例如 Rewrite ^(.+)$ $sheme://example.com$; Redirect;
 
$server_protocol                等同于request的协议，使用“HTTP/或“HTTP/
 
$server_addr request            到达的server的ip，一般获得此变量的值的目的是进行系统调用。为了避免系统调用，有必要在listen指令中指明ip，并使用bind参数。
 
$server_name                    请求到达的服务器名
 
$server_port                    请求到达的服务器的端口号
 
$uri                            等同于当前request中的URI，可不同于初始值，例如内部重定向时或使用index
```
# 三、conf文件是如何被解析
