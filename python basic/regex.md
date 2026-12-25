## **1. 常用 API 速查**

```
import re
```

|API|功能|返回值|
|---|---|---|
|`re.search()`|查找第一个匹配位置|Match / None|
|`re.match()`|从字符串开头匹配|Match / None|
|`re.fullmatch()`|整个字符串必须匹配|Match / None|
|`re.findall()`|查找所有匹配内容|List|
|`re.finditer()`|查找所有匹配对象|Iterator|
|`re.sub()`|替换匹配内容|String|
|`re.split()`|根据正则切割字符串|List|
|`re.compile()`|编译正则表达式|Pattern|

## **2. 查找匹配**

**re.search()**

在整个字符串中寻找第一个匹配：

```
s = "abc123def456"m = re.search(r'\d+', s)if m:    print(m.group())  # 123    print(m.start())  # 3    print(m.end())    # 6    print(m.span())   # (3, 6)
```

**re.match()**

只从字符串开头匹配：

```
re.match(r'\d+', '123abc')  # Matchre.match(r'\d+', 'abc123')  # None
```

**re.fullmatch()**

要求整个字符串都符合正则：

```
re.fullmatch(r'\d+', '123')    # Matchre.fullmatch(r'\d+', '123abc') # None
```

## **3. 查找所有匹配**

**re.findall()**

```
s = "abc123def456"result = re.findall(r'\d+', s)print(result)# ['123', '456']
```

有捕获组时，只返回捕获组内容：

```
s = "a1 b2 c3"re.findall(r'([a-z])(\d)', s)# [('a', '1'), ('b', '2'), ('c', '3')]
```

**re.finditer()**

返回 Match 对象，可以获取每个匹配的位置：

```
s = "abc123def456"for m in re.finditer(r'\d+', s):    print(m.group(), m.start(), m.end())# 123 3 6# 456 9 12
```

## **4. 替换字符串**

**re.sub()**

```
s = "abc123def456"result = re.sub(r'\d+', '#', s)# abc#def#
```

只替换前 N 个：

```
re.sub(r'\d+', '#', s, count=1)# abc#def456
```

使用函数动态替换：

```
re.sub(r'\d+', lambda m: str(int(m.group()) * 2), s)# abc246def912
```

## **5. 字符串切割**

**re.split()**

```
s = "apple,banana;orange grape"result = re.split(r'[,;\s]+', s)# ['apple', 'banana', 'orange', 'grape']
```

## **6. 常用 Regex Pattern**

|Pattern|含义|示例|
|---|---|---|
|`\d`|数字|0-9|
|`\D`|非数字|abc|
|`\w`|字母、数字、下划线|a_123|
|`\W`|非 `\w` 字符|@#$|
|`\s`|空白字符|空格、换行|
|`\S`|非空白字符|abc|
|`.`|除换行外任意字符|a、1、@|
|`^`|字符串开头|`^abc`|
|`$`|字符串结尾|`abc$`|
|`*`|0 次或多次|`a*`|
|`+`|1 次或多次|`a+`|
|`?`|0 次或 1 次|`a?`|
|`{n}`|恰好 n 次|`\d{3}`|
|`{m,n}`|m 到 n 次|`\d{2,4}`|
|`[abc]`|a、b、c 中任意一个|`[abc]`|
|`[^abc]`|除 a、b、c 外任意字符|`[^abc]`|
|`()`|捕获组|`(abc)`|
|`(?:)`|非捕获组|`(?:abc)`|
|`A\\|B`|A 或 B|`cat\\|dog`|

## **7. 贪婪匹配 vs 非贪婪匹配**

```
s = "<div>hello</div><div>world</div>"
```

贪婪匹配：

```
re.findall(r'<div>.*</div>', s)# ['<div>hello</div><div>world</div>']
```

非贪婪匹配：

```
re.findall(r'<div>.*?</div>', s)# ['<div>hello</div>', '<div>world</div>']
```

区别：

- `*`：尽可能匹配更多。
    
- `*?`：尽可能匹配更少。
    

## **8. Regex Flags**

```
re.search(pattern, s, flags=re.IGNORECASE)
```

|Flag|功能|
|---|---|
|`re.I`|忽略大小写|
|`re.M`|多行模式，改变 `^` 和 `$` 行为|
|`re.S`|`.` 可以匹配换行符|
|`re.X`|允许格式化书写正则|

## **9. LeetCode 特别常用的例子**

```
import re# 1. 提取所有数字re.findall(r'\d+', "a12b34")# ['12', '34']# 2. 删除所有非字母数字字符re.sub(r'[^a-zA-Z0-9]', '', "a@b#123")# 'ab123'# 3. 判断是否为纯数字bool(re.fullmatch(r'\d+', "123"))# True# 4. 连续空白字符替换成一个空格re.sub(r'\s+', ' ', "hello   world")# 'hello world'# 5. 提取邮箱re.findall(r'[\w.+-]+@[\w.-]+\.\w+', "a@gmail.com")# ['a@gmail.com']
```

**面试建议：优先熟悉这 6 个 API：**

1. `re.search()`
    
2. `re.findall()`
    
3. `re.finditer()`
    
4. `re.sub()`
    
5. `re.split()`
    
6. `re.fullmatch()`
    

尤其注意 `findall()` 和 `finditer()` 的区别：前者返回匹配内容，后者返回 Match 对象，可以拿到匹配位置。