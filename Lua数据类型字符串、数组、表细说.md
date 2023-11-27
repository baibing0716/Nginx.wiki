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
# 二、 数组
# 三、 表table