# 一、Lua脚本语言的应用
## 1.1 lua脚本语言的应用和特性---没有声明的变量也可以使用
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
    （a） nil 类型表示一种没有任何有效值，它只有一个值 -- nil             # print(type(aa)) 输出： nil   【aa变量不存在，但不会报错】

    （b） 对于全局变量和table，如果赋值为nil，表示delete                  

    （c） nil作为比较的时候，必须添加“”                                  # type(X) == nil  输出： false  type(X) == "nil" 输出： true 【X变量不存在】

--------------------------------------------------------------
tab1 = { key1 = "val1", key2 = "val2", "val3" }
for k, v in pairs(tab1) do
    print(k .. " - " .. v)                          
end
 
tab1.key1 = nil
for k, v in pairs(tab1) do
    print(k .. " - " .. v)
end

输出：
-- 第一部分的输出如下：
1 - val3                       -- val3的key未指定，默认从1开始
key2 - val2
key1 - val1

-- 第二部分的输出如下：
1 - val3                       -- tab1.key1 = nil将key1的键值对进行了删除
key2 - val2
--------------------------------------------------------------
(3) boolean --------Lua脚本语言只将nil和false看作是false，其余的都是true  

--------------------------------------------------------------            
if false or nil then
    print("至少有一个是 true")
else
    print("false 和 nil 都为 false")             -- 执行的else语句
end

if 0 then
    print("数字 0 是 true")                      -- 执行的if语句
else
    print("数字 0 为 false")
end
--------------------------------------------------------------
(4) string 
        （a）‘’和“”是一样的； 用"[[  ]]"包裹"一块"字符串

        （b）在对一个数字的字符串进行操作时，Lua会尝试将数字字符串转化为一个数字    print("2" + "6")  输出 8.0   【2 和 6的类型为字符串】

         (c) 字符串连接 ..                                                       print(127 .. 428) 输出 127428  print("a" .. 'b') 输出 ab

        （d）字符串长度 #                                                        len = "www.runoob.com"  print(#len) 输出 14
--------------------------------------------------------------
html = [[
<html>
<head></head>
<body>
    <a href="http://www.runoob.com/">菜鸟教程</a>
</body>
</html>
]]
print(html)

(5) number -------只有一种类型即double类型

(6) function -----函数被当作"First-Class Value"，函数可以被存储在变量中

-------------------------阶乘示例------------------------
-- function_test.lua 脚本文件
function factorial1(n)
    if n == 0 then
        return 1
    else
        return n * factorial1(n - 1)
    end
end
print(factorial1(5))                                     # 120
factorial2 = factorial1                                  # 函数名就是一个变量
print(factorial2(5))                                     # 120
-------------------------阶乘示例------------------------

-------------------------匿名函数------------------------
-- function_test2.lua 脚本文件
function testFun(tab,fun)                                # fun为匿名函数
        for k ,v in pairs(tab) do
                print(fun(k,v));                         # 实际调用fun 
        end
end

tab={key1="val1",key2="val2"};
testFun(tab,
function(key,val)                                        # 匿名函数
        return key.."="..val;
end
);
-------------------------匿名函数------------------------

(7) table
    
      （a） table的创建是通过“构造表达式”完成，最简单{}表示空表，也可以直接对table进行初始化

      （b） table本质是“关联数组”；  数组的index可以是数字也可以是字符串

      （c） Lua的数组的index默认是从1开始

      （d） Lua的table不会固定长度大小，有新数据add时table的长度会自动增长，未被初始化的table默认都是nil
--------------------------------------------------------
#!/usr/bin/lua

a = {}
a["k"] = "val" --add data

num = 10
a[num] = 22

a[num] = a[num] + 11

for k,v in pairs(a) do
   print(k .. " : " .. v)
end

输出：
10 : 33
k : val
--------------------------------------------------------
-- table_test2.lua 脚本文件
local tbl = {"apple", "pear", "orange", "grape"}
for key, val in pairs(tbl) do
    print("Key", key)
end

输出：
Key    1
Key    2
Key    3
Key    4
--------------------------------------------------------
-- table_test3.lua 脚本文件
a3 = {}
for i = 1, 10 do
    a3[i] = i
end
a3["key"] = "val"
print(a3["key"])
print(a3["none"])

输出：
val
nil
--------------------------------------------------------

(8) coroutine【Lua 协程】：拥有独立的stack、局部变量、和指令指针； 【共享全局变量和其它大部分东西】

    coroutine和thread的区别： 同一时刻coroutine只能运行一个； 处于running状态的coroutine只有被挂起的时候才会暂停;

                             同一时刻thread可以多个同时运行； 

(9) userdata 用户自定义数据主要是为了将C、C++的数据传递给Lua（struct或指针）
```
# 二、流程控制语句
## 2.1 循环
### 2.1.1 while循环
```
格式：
    while(condition)
        do
        statements
    end

while循环嵌套格式：
    while(condition)
    do
       while(condition)
       do
          statements
       end
       statements
    end
---------------------------------
示例：
    a=10
    while( a < 20 )
    do
        print("a 的值为:", a)
        a = a+1
    end    
---------------------------------
```
### 2.1.2 for循环
```
#################################
格式1： 数值for循环--------特点for数值循环的三个表达式在循环开始前一次性求值，以后都不再会求值*********
for var=exp1,exp2,exp3 do                             -- var从exp1变化到exp2，变化的步长递增步长为exp3, exp3不写默认为1
    <执行体>  
end  

示例1：
for i=10,1,-1 do
    print(i)
end

示例2：
function f(x)  
    print("function")  
    return x*2  
end
for i=1, f(5) do
    print(i)                                           -- 同示例1的打印 【原因：循环的三个表达式只会执行一次】
end
#################################
#################################
格式2： 泛型for循环--------通过迭代器函数遍历           --针对key-value格式的遍历 

示例1：
a = {"one", "two", "three"}
for i, v in ipairs(a) do                               --i 数组索引值 v对应index数组元素 ipairs时Lua语言的迭代器函数
    print(i, v)
end 

示例2：
days = {"Sunday","Monday","Tuesday","Wednesday","Thursday","Friday","Saturday"}  
for i,v in ipairs(days) do
    print(v)
end  
#################################
```
### 2.1.3 repeat...until循环
```
格式：
    repeat
        statements
    until( condition )

示例：
    a = 10
    repeat
        print("a的值为:", a)
        a = a + 1
    until( a > 15 )
```
## 2.1.4 其它关键字------没有continue关键字
```
break终止循环 

goto 跳转到lable                      -- label的格式 :: Label ::

示例1：
local a = 1
::label:: print("--- goto label ---")

a = a+1
if a < 3 then
    goto label                       -- a 小于 3 的时候跳转到标签 label
end

输出：
--- goto label ---
--- goto label ---

示例2：
i = 0
::s1:: do                            -- 标签为s1  do ... end包裹了执行体
  print(i)
  i = i+1
end
if i>3 then
  os.exit()   -- i 大于 3 时退出
end
goto s1

输出： 0 1 2 3
``` 
## 2.2 条件判断
```
(1) 最简单的if语句格式

if(布尔表达式) then
   --[ 在布尔表达式为 true 时执行的语句 --]
end

示例：
a = 10;
if (a < 20) then
   print("a 小于20");
end
print("a的值为：", a)

(2) if else 语句
if(布尔表达式) then
   --[ 布尔表达式为 true 时执行该语句块 --]
else
   --[ 布尔表达式为 false 时执行该语句块 --]
end

示例：
a = 100;
if (a < 20) then
   print("a 小于20");
else
   print("a 大于20");
end
print("a的值为：", a)

(3) if else if else语句
格式：
if( 布尔表达式 1) then
   --[ 在布尔表达式 1 为 true 时执行该语句块 --]

elseif( 布尔表达式 2) then
   --[ 在布尔表达式 2 为 true 时执行该语句块 --]

elseif( 布尔表达式 3) then
   --[ 在布尔表达式 3 为 true 时执行该语句块 --]
else 
   --[ 如果以上布尔表达式都不为 true 则执行该语句块 --]
end

示例：
a = 100;
if (a == 20) then
   print("a 等于20");
else if (a == 30) then
   print("a 等于30");
else if (a == 40) then
   print("a 等于40");
else 
   print("没有匹配a的值")
end
print("a的值为：", a)
```