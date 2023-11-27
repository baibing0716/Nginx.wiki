> 特殊运算符: (1) ~= 不等于      (2)and or not 表示与、或、非<br/>

> (3) .. 连接两个字符串          (4)# 一元运算符 返回字符串、表的len

# 一、 Lua的函数
## 1.1 Lua的函数作用
```
(1) 完成指定的任务--------实现某个过程,这种情况下函数作为调用语句使用

(2) 计算返回值   ---------函数作为赋值语句使用
```
## 1.2 Lua函数的格式
```
[local]  function  函数名(参数1, 参数2, ..., 参数n)
    执行体
    return 返回值1, 返回值2, ..., 返回值n
end
```
## 1.3 Lua函数【单个返回值】的示例
```
function max(num1, num2)

   if (num1 > num2) then
      result = num1;
   else
      result = num2;
   end

   return result;
end
-- 调用函数
print("两值比较最大值为 ",max(10,4))
print("两值比较最大值为 ",max(5,6))
```
## 1.4 Lua函数【多个返回值】的示例
```
function maximum (a)
    local mi = 1             -- 最大值索引
    local m = a[mi]          -- 最大值
    for i,val in ipairs(a) do
       if val > m then
           mi = i
           m = val
       end
    end
    return m, mi
end

print(maximum({8,10,23,12,5}))            -- 输出  23   3
```
## 1.5 【Lua函数作为参数传递给其它函数】
```
----第一部分
myprint = function(param)
   print("这是打印函数 -   ##",param,"##")
end

----第二部分
function add(num1,num2,functionPrint)
   result = num1 + num2   
   functionPrint(result)                                               -- functionPrint调用传递的函数参数
end

----第三部分
myprint(10)                                                            
add(2,5,myprint)                                                       -- myprint 函数作为参数传递
```
## 1.6 【可变参数】函数
```
---------------------------------函数参数可变参数列表-----------------------------------------
function average(...)                                                  -- ...表示可变参数
   result = 0
   local arg={...}                                                     -- arg 为一个表，局部变量                        
   for i,v in ipairs(arg) do
      result = result + v
   end
   print("总共传入 " .. #arg .. " 个数")                                ---> 等价写法  print("总共传入 " .. select("#", ...) .. " 个数")                     
   return result/#arg                                                  -- #arg表示可变参数的个数 等价写法 return result / select("#", ...)
end

print("平均值为",average(10,5,3,4,5,6))

---------------------------------函数参数部分为不可变----------------------------------------
function fwrite(fmt, ...)                                              ---> 固定的参数fmt
    return io.write(string.format(fmt, ...))    
end

fwrite("runoob\n")                                                     --->fmt = "runoob", 没有变长参数。  
fwrite("%d%d\n", 1, 2)                                                 --->fmt = "%d%d", 变长参数为 1 和 2

-----------------------------------遍历可变参数函数------------------------------------------
function f(...)
    a = select(3,...)                                                  --> 从第三个位置开始，变量 a 对应右边变量列表的第一个参数
    print (a)
    print (select(3,...))                                              --> 打印所有列表参数
end

f(0,1,2,3,4,5)

输出：
2
2       3       4       5

####### 总结
select('#', …)        返回可变参数的长度

select(n, …)          用于返回从起点 n 开始到结束位置的所有参数列表

------------------------------------------------------------------------------------------
示例：
do  
    function foo(...)  
        for i = 1, select('#', ...) do  -->获取参数总数
            local arg = select(i, ...); -->读取参数，arg 对应的是右边变量列表的第一个参数
            print("arg", arg);  
        end  
    end  
 
    foo(1, 2, 3, 4);  
end

输出：
arg    1
arg    2
arg    3
arg    4
```
# 二、 再说Lua迭代器------通C++中iterator概念一致
## 2.1  泛型for循环引出
```
格式： 
for k, v in pairs(t) do                        -------> （1）迭代函数 pairs()  （2）状态常量t   （3）控制变量 k,v键值对
    print(k, v)
end

示例：
array = {"Google", "Runoob"}

for key,value in ipairs(array)
do
   print(key, value)
end
```
## 2.2 【无状态】的迭代器
```
-------------------------------------------------------------------------
for i,n in square,3,0                             ---> 无状态迭代器遍历 i 索引不变 状态常量 3 
do
   print(i,n)
end

输出结果：
1    1
2    4
3    9
-------------------------------------------------------------------------
-------------------------------------------------------------------------
function iter (a, i)
    i = i + 1
    local v = a[i]
    if v then
       return i, v
    end
end
 
function ipairs (a)
    return iter, a, 0
end

执行流程： 调用 ipairs(a) 开始循环时， 初始值： 迭代器函数iter  状态常量 a    控制变量的初始值 0

          再调用 iter(a,0) 返回 1, a[1]（除非 a[1]=nil）;  第二次迭代调用 iter(a,1) 返回 2;   ......直到第一个 nil 元素
-------------------------------------------------------------------------
```
## 2.3 【多状态】的迭代器
```
// 迭代器要保存遍历过程中多个状态信息 （1）闭包  （2）将状态信息封装在table结构中，然后将table作为迭代器状态常量
array = {"Google", "Runoob"}

function elementIterator (collection)
   local index = 0
   local count = #collection
   -- 闭包函数
   return function ()
      index = index + 1
      if index <= count
      then
         --  返回迭代器的当前元素
         return collection[index]
      end
   end
end

for element in elementIterator(array)
do
   print(element)
end
```
