# 一、Lua脚本语言的应用
## 1.1 lua脚本语言的应用和特性
```
应用层网关 openresty  内嵌Lua

游戏框架   skynet     内嵌Lua

Lua的特点： （1）轻量级  编译后仅100K   （2） 可扩展 为C和C++   （3）其它特性

         支持面向过程(procedure-oriented)编程和函数式编程(functional programming)；
 
         自动内存管理；只提供了一种通用类型的表（table），用它可以实现数组，哈希表，集合，对象；                   【table】

         语言内置模式匹配；闭包(closure)；函数也可以看做一个值；提供多线程（协同进程，并非操作系统所支持的线程）支持【closure、coroutine】

         通过闭包和table可以很方便地支持面向对象编程所需要的一些关键机制，比如数据抽象，虚函数，继承和重载等。      【closure + table】
```