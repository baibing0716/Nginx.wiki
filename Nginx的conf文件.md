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
# 三、conf文件是如何被解析
