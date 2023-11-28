# 一、 字符串
## 1.1 Lua中字符串的表示方法
```
(1) 单引号间的字符
local str1 = 'This is a string.'
local str2 = 'This is also a string.'

(2) 双引号间的字符

local str = "Hello, "
str = str .. "World!"  -- 创建一个新的字符串并将其赋值给str
print(str)  -- 输出 "Hello, World!"

(3) [[ 与 ]]间的一串字符

local multilineString = [[
    This is a multiline string.
    It can contain multiple lines of text.
    No need for escape characters.
]]

print(multilineString)
```
## 1.2 字符串的常见函数
```
（0）字符串截取
     string.sub(s, i[, j])                               # s 要截取的主串  i 截取start j 截取的end【默认-1 表示最后一个字符】
（1）字符串长度计算
     local myString = "Hello, RUNOOB!"
     local length = string.len(myString)                 # 计算字符串的长度  输出14
     local length2 = utf8.len(myString)                  # 计算字符串中的长度（字符个数）

（2）字符串大小写转换
     string.upper(myString)  
     string.lower(myString)

（3） 字符串的替换
     string.gsub(mainString, findString, replaceString, num)       # mainString 为要操作的字符串， findString 为被替换的字符，
                                                                   # replaceString 要替换的字符，num 替换次数
     string.gsub("aaaa", "a", "z", 3)                              # 输出 zzza 3

（4） 字符串的查找

     string.find(str, substr, [init, [plain]])                     # 在主串str中查找substr，如果匹配，则返回startIndex和endIndex,不存在返回NIL
                                                                   
     init: 指定子串在主串中搜索的起始位置，默认1，可以为负数，表示从后往前数的n个字符个数

     plain: 表示是否使用简单模式，默认fasle， true只做简单查找子串，false则表示可以用正则匹配

     string.find("Hello Lua user", "Lua", 1)                       # 输出 7 9

（5） 字符串的格式化

     string.format(...)                                            # 返回一个类似printf的格式化字符串
 
     string.format("the value is %d", 4)                           # 输出 the value is: 4

（6） 将数字和ASCII码对应的字符进行转换
     string.char(97, 98, 99, 100)                                  # abcd char将整型数字转化为字符并连接
     string.byte("ABCD", 4)                                        # 68   byte将某个字符转化为整数值 (D转化为数字)
     string.byte("ABCD")                                           # 68   byte将某个字符转化为整数值 (默认转化的为第一个数字)

（7） 字符串的复制
     string.rep("abcd", 2)                                         # abcdabcd

 (8)  字符串拼接
     print("www.runoob.".."com")                                   # www.runoob.com 链接两个字符串

 (9) 字符串匹配返回迭代器函数

     for word in string.gmatch("Hello Lua User", "%a+") do
         print(word)                                               # 输出 Hello Lua User
     end

     string.gmatch(str, pattern) 返回一个迭代器函数，每一次调用这个函数，返回一个在字符串 str 找到的下一个符合 pattern 描述的子串; 

     如果参数 pattern 描述的字符串没有找到，迭代函数返回nil

 (10) 字符串匹配中返回第一个配对
      string.match("I have 2 questions for you.", "%d+ %a+")       # 输出 2 questions
    
      string.match(str, pattern, init) 只寻找源字串str中的第一个配对. 参数init可选, 指定搜寻过程的起点, 默认为1
 
      在成功配对时, 函数将返回配对表达式中的所有捕获结果; 如果没有设置捕获标记, 则返回整个配对字符串. 当没有成功的配对时, 返回nil
```
# 二、 数组---实现通过table
## 2.1 一维数组
```
Lua中的数组： 类似Python中的List，存储一组值，数据类型可能不一致（起始Index = 1，实现通过table）

一维数组：
local myArray = {10, 20, 30, 40, 50}

-- 访问数组元素
print(myArray[1])                -- 输出 10
print(myArray[3])                -- 输出 30

-- 修改数组元素
myArray[2] = 22

-- 添加数组元素
myArray[#myArray + 1] = 60

-- 删除数组元素
table.remove(myArray, 3)         --【删除第三个元素 即30】

-- 计算数组长度
local length = #myArray
print(length)                    -- 输出 5

-- 循环遍历数组
for i, #myArray do
    print(myArray[i])
end

-- 数组的默认startIndex = 1
array = {"Lua", "Tutorial"}
for i= 0, 2 do
   print(array[i])              -- 输出 nil Lua Tutorial
end

-- 数组的索引为负数
array = {}

for i= -2, 2 do                -- 指定数组的索引值从-2开始 
   array[i] = i *2 
end

for i = -2,2 do
   print(array[i])             -- 输出 -4 -2 0 2 4
end
```
## 2.2 多维数组
```
# 三行三列数组

-- 初始化数组
array = {}
for i=1,3 do
   array[i] = {}
      for j=1,3 do
         array[i][j] = i*j
      end
end

-- 访问数组
for i=1,3 do
   for j=1,3 do
      print(array[i][j])
   end
end
```
# 三、 表table
## 3.1 table作用创建不同的数据结构
```
table: 使用关联型数组，任意类型的值【不包括nil】作为数组的索引，构建其它数据类型

table： size不固定，可以动态扩容； 

table： 实现了 moudle、package、Object
  
        实现了 array、dictionary
```
## 3.2 table的构造作为dict
```
mytable = {}
print("mytable 的类型是 ",type(mytable))                 --- 输出: mytable 的类型是 table

mytable[1]= "Lua"
mytable["wow"] = "runoob"

alternatetable = mytable                               -- alternatetable和mytable的是指同一个 table， 类似shared_ptr的赋值
alternatetable["wow"] = "Hello"
print("mytable 索引为 wow 的元素是 ", mytable["wow"])   -- 输出： mytable 索引为 wow 的元素是Hello

--释放变量
alternatetable = nil
print("alternatetable 是 ", alternatetable)             -- 输出：alternatetable 是nil

-- mytable 仍然可以访问
print("mytable 索引为 wow 的元素是 ", mytable["wow"])    -- 输出： mytable 索引为 wow 的元素是Hello
```
## 3.3 table的常用API
```
(1) table的连接
    
    table.concat (table [, sep [, start [, end]]])      -- table对象 sep分隔符 table对象的startIndex起始 和 table对象的endIndex结束

    示例：
    fruits = {"banana","orange","apple"}

    print("连接后的字符串 ",table.concat(fruits))        -- bananaorangeapple

    print("连接后的字符串 ",table.concat(fruits,", "))   -- banana, orange, apple

    print("连接后的字符串 ",table.concat(fruits,", ", 2,3)) -- orange, apple 

(2) table的元素插入、删除

    table.insert (table, [pos,] value)                  -- table对象，在pos位置插入一个value元素 pos默认为数组的尾部

    table.remove (table [,pos])                         -- 删除位于pos位置元素（默认删除最后一个元素） 删除中间的元素，其余元素会前移

    示例：
    table.insert(fruits,"mango")                         -- 在fruits数组的尾部插入mango元素

    table.insert(fruits,2,"grapes")                      -- 在fruits数组的index =2 位置插入grapes元素

    table.remove()                                       -- 删除fruits[5]  = mango 结果为 fruits[5] = nil （）

    table.remove(fruits, 2)                              -- 删除fruits[2] = grapes 结果为 fruits[2] = oranges

(3) table的排序

    table.sort (table [, comp])                          -- 对table对象进行升序操作

    fruits = {"banana","orange","apple","grapes"}
    print("排序前")
    for k,v in ipairs(fruits) do
        print(k,v)
    end

    table.sort(fruits)                                   -- 对table的排序
    print("排序后")
    for k,v in ipairs(fruits) do
        print(k,v)
    end
```
# 四、Lua的模块、包（table实现）
## 4.1 Lua模块
```
Lua模块的本质： 讲就是将某个文件的全局变量、函数等组成一个table， 然后将table返回供其它文件调用

---------------------------------定义Lua模块---------------------------------
-- 文件名为 module.lua
-- 定义一个名为 module 的模块
module = {}
 
-- 定义一个常量
module.constant = "这是一个常量"                 -- moudle.constant 全局变量
 
-- 定义一个函数
function module.func1()                          -- moudle.fun1
    io.write("这是一个公有函数！\n")           
end
 
local function func2()                           -- 私有函数不提供给外部
    print("这是一个私有函数！")
end
 
function module.func3()                          -- 通过moudle.func3包裹私有函数
    func2()
end
 
return module                                    --返回组织后的moudle
---------------------------------定义Lua模块---------------------------------

---------------------------------加载Lua模块---------------------------------
-- test_module.lua 文件

require("module")                           -- 另外写法 local m = require("module")
print(module.constant)                      -- print(m.constant)
module.func3()                              -- m.func3()
---------------------------------加载Lua模块---------------------------------
```
## 4.2 Lua模块的加载机制
```
require导入模块的搜索机制： （1）搜索Lua文件Path存放在全局变量 package.path 中，package.path = LUA_PATH环境变量中的值

                           （2）LUA_PATH 不存在编译时， 默认路径初始化 ~/.profile 或 ~/.bashrc

（I）把“~/lua/”路径添加到LUA_PATH环境变量中

export LUA_PATH="~/lua/?.lua;;"              # 文件路径以 ";" 号分隔，最后的 2 个 ";;" 表示新加的路径后面加上原来的默认路径

source ~/.profile

(II) 假定package.path的值是
     /Users/dengjoe/lua/?.lua;./?.lua;/usr/local/share/lua/5.1/?.lua;/usr/local/share/lua/5.1/?/init.lua;/usr/local/lib/lua/5.1/?.lua;/usr/local/lib/lua/5.1/?/init.lua

     调用require("moudle")时尝试打开以下文件目录去搜索目标

      /Users/dengjoe/lua/module.lua;
      ./module.lua
      /usr/local/share/lua/5.1/module.lua
      /usr/local/share/lua/5.1/module/init.lua
      /usr/local/lib/lua/5.1/module.lua
      /usr/local/lib/lua/5.1/module/init.lua
     
     如果找到了目标文件，则会调用 package.loadfile 来加载模块; 否则，就会去找 C 程序库 搜索全局变量 package.cpath获取，而变量则是通过LUA_CPATH初始化;

     这样搜索的文件就是dll或so文件，如果搜索到那么require 就会通过 package.loadlib 来加载它;
```
## 4.3 C语言包作为动态库供Lua模块进行调用
```
Lua提供了一个loadlib的函数提供了所有动态库连接的概念

loadlib(动态库的绝对路径, "初始化函数")

--- 写法1
local path = "/usr/local/lua/lib/libluasocket.so"                 # C语言动态库的绝对路径

local f = loadlib(path, "luaopen_socket")                         # 加载动态库，并执行luaopen_socket初始化函数

--- 写法2
local path = "/usr/local/lua/lib/libluasocket.so"                 --或者 path = "C:\\windows\\luasocket.dll"，这是 Window 平台下
local f = assert(loadlib(path, "luaopen_socket"))
f()                                                               -- 真正打开库
```