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