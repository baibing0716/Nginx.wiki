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
use 用户名 组名;                               # 配置Nginx服务的用户 用户组

worker_processes 8;                           # 工作进程数 通常设为CPU数量或2倍CPU数量

进程PID 存放路径;                              # 指定进程的存放路径

worker_rlimit_nofile 204800;                  # 每个进程所能打开的最大文件数量 通常与 ulimit -n的数量保持一致

use epoll;                                    # IO多路复用Linux采用 FreeBSD采用kqueue Window不设置该选项

worker_connections 204800;                    # 每个进程连接最大进程数 Nginx连接数 = worker_processes * worker_connections;

keepalive_timeout 60;                         # keepalive超时时间 TCP连接的保活时长

client_header_buffer_size 4k;                 # 客户端请求的header buffer size, 通常和系统分页size一致

open_file_cache max = 65535 inactive = 60s;   # 给打开的文件指定缓存，默认disable, max指定缓存数量，通常和打开的文件数一致，inactive指经过60s没被请求则删除缓存

open_file_cache_valid  80s;                   # 检查缓存有效信息（频率）

open_file_cache_min_uses 1;                   # open_file_cache指令中的inactive参数时间内文件最少使用次数，若在60s，使用超过1次，则fd一直存在缓存中，若不满足则删除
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
```
# 三、conf文件是如何被解析
