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
## 1.2 lua脚本的基本知识
```
(1) 写Lua脚本
类比shell脚本 格式

#!/usr/local/bin/lua
print("hello lua")

(2) Lua的注释

单行注释： --  

多行注释： --[[
             注释行1
             注释行2 
          --]]

(3) Lua脚本语言区分大小写 变量名的命名方式与C、C++一致


(4) 默认情况下，变量总认为是全局的，【全局变量不需要声明，给一个变量赋值即创建了个全局变量】，即使在函数内部的变量只要没有local在前面修饰该变量就是全局的

    访问一个未初始化的全局变量也不会出错，得到结果是nil， 删除全局变量只需将变量赋值为nil即可【变量为nil就认为此变量不存在】
```
## 1.3 lua的数据类型
```
数据类型	        描述
nil	                这个最简单，只有值nil属于该类，表示一个无效值（在条件表达式中相当于false）。

boolean	                包含两个值：false和true。

number	                表示双精度类型的实浮点数

string	                字符串由一对双引号或单引号来表示

function	        由 C 或 Lua 编写的函数

userdata	        表示任意存储在变量中的C数据结构

thread	                表示执行的独立线路，用于执行协同程序

table	                Lua 中的表（table）其实是一个"关联数组"（associative arrays），数组的索引可以是数字、字符串或表类型。
                        在 Lua 里，table 的创建是通过"构造表达式"来完成，最简单构造表达式是{}，用来创建一个空表。
```
## 1.4  数据类型的细说
```
(1) 查看Lua的数据类型--------type(变量名)

print(type("Hello world"))      --> string
print(type(10.4*3))             --> number
print(type(print))              --> function
print(type(true))               --> boolean
print(type(nil))                --> nil
print(type({}))                 --> table

(2) nil

(3) boolean

(4) string

(5) number

(6) function

(7) table

(8) coroutine【Lua 协程】：拥有独立的stack、局部变量、和指令指针； 【共享全局变量和其它大部分东西】

    coroutine和thread的区别： 同一时刻coroutine只能运行一个； 处于running状态的coroutine只有被挂起的时候才会暂停;

                             同一时刻thread可以多个同时运行； 

(9) userdata 用户自定义数据主要是为了将C、C++的数据传递给Lua（struct或指针）
```