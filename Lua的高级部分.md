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

(2) resume

(3) yeild

(4) 协程状态获取

(5) 协程ID获取
```
# 三、 Lua的文件IO
# 四、 Lua的面向对象浅述