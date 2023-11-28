# 一、 Lua的元表（metatable)
## 1.1 元表
```
元表metatable的作用： 修改table的行为，每个行为关联对应的元方法；        （详见下面示例）

元表操作很重要函数： 

    （1）setmetatable(table,metatable)            对指定 table 设置元表(metatable)，如果元表(metatable)中存在 __metatable 键值，setmetatable 会失败

    （2）getmetatable(table)                      返回对象的元表(metatable)
```
## 1.2 元方法
```
__index             通过该键来访问table

__newindex          通过该键来更新table

__call              调用一个值时使用

__tostring          修改表的输出行为

__add	            对应的运算符 '+'.

__sub	            对应的运算符 '-'.

__mul	            对应的运算符 '*'.

__div	            对应的运算符 '/'.

__mod	            对应的运算符 '%'.

__unm	            对应的运算符 '-'.

__concat	    对应的运算符 '..'.

__eq	            对应的运算符 '=='.

__lt	            对应的运算符 '<'.

__le	            对应的运算符 '<='.

Lua查找表元素规则：
   1.在表中查找，如果找到，返回该元素，找不到则继续

   2.判断该表是否有元表，如果没有元表，返回 nil，有元表则继续

   3.判断元表有没有 __index 方法，如果 __index 方法为 nil，则返回 nil；如果 __index 方法是一个表，则重复 1、2、3；如果 __index 方法是一个函数，则返回该函数的返回值。
```
## 1.3 示例
```
(1) __index方法示例

mytable = setmetatable({key1 = "value1"}, {
  __index = function(mytable, key)
    if key == "key2" then
      return "metatablevalue"
    else
      return nil
    end
  end
})

print(mytable.key1,mytable.key2)

分析：
mytable 表赋值为 {key1 = "value1"}。

mytable 设置了元表，元方法为 __index。

在mytable表中查找 key1，如果找到，返回该元素，找不到则继续。

在mytable表中查找 key2，如果找到，返回 metatablevalue，找不到则继续。

判断元表有没有__index方法，如果__index方法是一个函数，则调用该函数。

元方法中查看是否传入 "key2" 键的参数（mytable.key2已设置），如果传入 "key2" 参数返回 "metatablevalue"，否则返回 mytable 对应的键值。

（2）__newindex
mymetatable = {}
mytable = setmetatable({key1 = "value1"}, { __newindex = mymetatable })

print(mytable.key1)

mytable.newkey = "新值2"
print(mytable.newkey,mymetatable.newkey)

mytable.key1 = "新值1"
print(mytable.key1,mymetatable.key1)

(3) __add
function table_maxn(t)
    local mn = 0
    for k, v in pairs(t) do
        if mn < k then
            mn = k
        end
    end
    return mn
end

-- 两表相加操作
mytable = setmetatable({ 1, 2, 3 }, {
  __add = function(mytable, newtable)
    for i = 1, table_maxn(newtable) do
      table.insert(mytable, table_maxn(mytable)+1,newtable[i])
    end
    return mytable
  end
})

secondtable = {4,5,6}

mytable = mytable + secondtable
        for k,v in ipairs(mytable) do
print(k,v)
end

(4) __call方法

function table_maxn(t)
    local mn = 0
    for k, v in pairs(t) do
        if mn < k then
            mn = k
        end
    end
    return mn
end

-- 定义元方法__call
mytable = setmetatable({10}, {
  __call = function(mytable, newtable)
        sum = 0
        for i = 1, table_maxn(mytable) do
                sum = sum + mytable[i]
        end
    for i = 1, table_maxn(newtable) do
                sum = sum + newtable[i]
        end
        return sum
  end
})
newtable = {10,20,30}
print(mytable(newtable))

（5） __tostring方法
mytable = setmetatable({ 10, 20, 30 }, {
  __tostring = function(mytable)
    sum = 0
    for k, v in pairs(mytable) do
                sum = sum + v
        end
    return "表所有元素的和为 " .. sum
  end
})
print(mytable)
```
# 二、 Lua的协程（coroutine）
## 2.1 协程的API
```
(1) 创建协程

local co = coroutine.create(func)               # 创建协程对象，返回协程对象；参数是一个函数， 和resume配合使用时候唤醒函数并调用

(2) resume

local status, result = coroutine.resume(co)     # 启动协程 

local status, result = coroutine.resume(co, 40) # 启动协程, 并传入一个值

(3) yeild

local val = coroutine.yield("暂停当前协程的执行")# 暂停当前协程的运行

(4) 协程状态获取

local status = coroutine.status(co)            # 获取当前协程的状态 dead suspending running（三种）

(5) 协程ID获取

local coID = coroutine.running()               # 获取当前协程ID

(6) 协程包装器                                 # 将协程对象作为可调用函数对象

co = coroutine.wrap(
    function(i)
        print(i);
    end
)

co(5)
```
## 2.2 协程示例
```
function foo()
    print("11111111")
    local value = coroutine.yield("22222222")
    print("协同程序 foo 恢复执行，传入的值为: " .. tostring(value))
    print("33333333")
end

local co = coroutine.create(foo)                                 -- 创建协同程序

local status, result = coroutine.resume(co)                      -- 启动协同程序
print(result)                                                    -- 输出: 22222222

status, result = coroutine.resume(co, 42)                        -- 恢复协同程序的执行，并传入一个值
print(result)                                                    -- 输出: 协同程序 foo 恢复执行，传入的值为: 42

输出：
11111111
22222222
协同程序 foo 恢复执行，传入的值为:42
33333333
nil

-------------------------------生产者消费者------------------------------------
local newProductor

function productor()
     local i = 0
     while true do
          i = i + 1
          send(i)     -- 将生产的物品发送给消费者
     end
end

function consumer()
     while true do
          local i = receive()     -- 从生产者那里得到物品
          print(i)
     end
end

function receive()
     local status, value = coroutine.resume(newProductor)
     return value
end

function send(x)
     coroutine.yield(x)     -- x表示需要发送的值，值返回以后，就挂起该协同程序
end

-- 启动程序
newProductor = coroutine.create(productor)
consumer()

输出：
1 2 3 ......
-------------------------------生产者消费者------------------------------------
-- coroutine_test.lua 文件
-- 创建了一个新的协同程序对象 co，其中协同程序函数打印传入的参数 i
co = coroutine.create(
    function(i)
        print(i);
    end
)
-- 使用 coroutine.resume 启动协同程序 co 的执行，并传入参数 1。协同程序开始执行，打印输出为 1
coroutine.resume(co, 1)   -- 1

-- 通过 coroutine.status 检查协同程序 co 的状态，输出为 dead，表示协同程序已经执行完毕
print(coroutine.status(co))  -- dead
 
print("----------")

-- 使用 coroutine.wrap 创建了一个协同程序包装器，将协同程序函数转换为一个可直接调用的函数对象
co = coroutine.wrap(
    function(i)
        print(i);
    end
)
 
co(1)
 
print("----------")
-- 创建了另一个协同程序对象 co2，其中的协同程序函数通过循环打印数字 1 到 10，在循环到 3 的时候输出当前协同程序的状态和正在运行的线程
co2 = coroutine.create(
    function()
        for i=1,10 do
            print(i)
            if i == 3 then
                print(coroutine.status(co2))  --running
                print(coroutine.running()) --thread:XXXXXX
            end
            coroutine.yield()
        end
    end
)

-- 连续调用 coroutine.resume 启动协同程序 co2 的执行
coroutine.resume(co2) --1
coroutine.resume(co2) --2
coroutine.resume(co2) --3

-- 通过 coroutine.status 检查协同程序 co2 的状态，输出为 suspended，表示协同程序暂停执行
print(coroutine.status(co2))   -- suspended
print(coroutine.running())
 
print("----------")

输出：
1
dead
----------
1
----------
1
2
3
running
thread: 0x7fb801c05868    false
suspended
thread: 0x7fb801c04c88    true
----------
```
## 2.3 协程和线程的区别
```
调度： 线程由OS决定抢占式调度机制    协程由用户自定义调度

并发： 线程支持并发                 协程在某一时刻只能有一个在运行

内存： 线程 独立堆栈、上下文         协程共享堆栈、上下文

数据共享： 线程共享加锁             协程可以通过参数传递，数据隔离性较好
```
# 三、 Lua的文件IO
## 3.1 简单模式文件读写
```
file = io.open("test.lua", "r")                       -- 以只读方式打开文件

io.input(file)                                        -- 设置默认输入文件为 test.lua

print(io.read())                                      -- 输出文件第一行

io.close(file)                                        -- 关闭打开的文件

file = io.open("test.lua", "a")                       -- 以追加的方式打开只写文件

io.output(file)                                       -- 设置默认输出文件为 test.lua

io.write("--  test.lua 文件末尾注释")                  -- 在文件最后一行添加 Lua 注释

io.close(file)                                         -- 关闭打开的文件

---------------------------------rw的时候模式------------------------------------
io.read("*n")                                          # 读取一个数字并返回

io.read("*a")                                          # 读取整个文件并返回

io.read("*l")                                          # 读取下一行并返回 在文件尾EOF返回nil

io.read(8)                                             # 读取8个字符的字符串并返回
---------------------------------rw的时候模式------------------------------------
io.tmpfile():返回一个临时文件句柄，该文件以更新模式打开，程序结束时自动删除

io.type(file): 检测obj是否一个可用的文件句柄

io.flush(): 向文件写入缓冲中的所有数据

io.lines(optional file name): 返回一个迭代函数，每次调用将获得文件中的一行内容，当到文件尾时，将返回 nil，但不关闭文件。
```
## 3.2 完全模式的IO
```
// 同一时间对多个文件处理 使用 file::函数名 替换 io.函数名

file = io.open("test.lua", "r")                                   -- 以只读方式打开文件

print(file:read())                                                -- 输出文件第一行

file:close()                                                      -- 关闭打开的文件

file = io.open("test.lua", "a")                                   -- 以附加的方式打开只写文件

file:write("--test")                                              -- 在文件最后一行添加 Lua 注释

file:close()                                                      -- 关闭打开的文件

其余的方法与简单模式用户雷同
for line in io.lines("main.lua") do
　　print(line)
end
```