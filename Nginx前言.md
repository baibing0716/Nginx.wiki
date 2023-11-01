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
