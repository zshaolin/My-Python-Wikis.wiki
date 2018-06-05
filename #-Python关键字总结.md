# Python 关键字详解



## 简介

每种编程语言都预先保留了一些标识符，来表示一些特殊含义。编程语言众多，每种编程语言的关键字都不相同。Python的关键字可以用```keyword``` 模块获得。

## 获取关键字列表

```
>>> import keyword
>>> keyword.kwlist

['False', 'None', 'True', 'and', 'as', 'assert', 'break', 'class', 'continue', 'def', 'del', 'elif', 'else', 'except', 'finally', 'for', 'from', 'global', 'if', 'import', 'in', 'is', 'lambda', 'nonlocal', 'not', 'or', 'pass', 'raise', 'return', 'try', 'while', 'with', 'yield']

```

## 关键字判断

```
>>> keyword.iskeyword(‘and’)
Ture
```

## 关键字含义
| 判断与循环   |   |   |
| :--------:   | :-----:   | :----: |
| if        | for     |   continue    |
| elif        | while    |   and    |
| else       | break      |   or   |
| is      | not      |   in   |


* 1.1 if 语法
* 1.2 while 语法

可携带一个可选的else语句

```
while condition：

        do something

else：

        do something
```

注：else语句是可选的，但是使用while语句时一定要注意判断语句可以跳出！
* 1.3 for 语法

for循环也带一个可选的else语句（跳出for循环时执行，但如果从break语句跳出，则不执行else语句块中的代码）

```
for  i in range（1，10，2）：

        do something

        if  condition:

              break

else:

       do something
```


for 的列表解析用法：

```
for items in list:
    print items
```

* 1.4 and ... or 语法

python的and/or操作与其他语言不同的是它的返回值是参与判断的两个值之一，所以我们可以通过这个特性来实现Python下的 a ? b : c !

有C语言基础的知道 “ a ? b : c ! ” 语法是判断 a，如果正确则执行b，否则执行 c！

* 1.5 is,not

用来判断同一性

| 函数、模块、类   |   |   |
| :--------:   | :-----:   | :----: |
| from        | import     |   as   |
| def        | pass   |   lambda    |
| return       | class      |     |


* 2.1 模块
* 2.2 函数
   
   def pass
   
   lambda
   



| 异常  |   |   |
| :--------:   | :-----:   | :----: |
| try       | except     |   finally  |
| raise     |            |            |

将可能出现的异常放在```try:```后面的语句中，使用except关键字捕获一定的异常并在接下来的语句块中做相应的操作，而在finally中接的是无论出现什么异常总在执行最后做finally：后面的语句块。

raise关键字是在一定情况下引发异常，通常结合自定义的异常类型使用。


| 其他 |   |   |
| :--------:   | :-----:   | :----: |
| print       | del    |   global  |
| with    |    assert        |            |

* 4.1 global 关键字

* 4.2 with 关键字

with 语句适用于对资源进行访问的场合，确保不管使用过程中是否发生异常都会执行必要的“清理”操作，释放资源，比如文件使用后自动关闭、线程中锁的自动获取和释放等。






## 后注
* 1.[浅谈 Python 的 with 语句](https://www.ibm.com/developerworks/cn/opensource/os-cn-pythonwith/index.html)


## * yield

[yield 关键字](https://github.com/zshaolin/My-Python-Wikis/wiki/%23-yield-%E5%85%B3%E9%94%AE%E5%AD%97)


为了精通yield，你必须理解：当你调用这个函数的时候，函数内部代码并不立即执行，这个函数只是返回一个生成器对象。

那么，函数内的代码什么时候执行呢？当你使用for进行迭代的时候。

第一次迭代中你的函数会执行，从开始到达 yield 关键字，然后返回 yield 后的值作为第一次迭代的返回值. 然后，每次执行这个函数都会继续执行你在函数内部定义的那个循环的下一次，再返回那个值，直到没有可以返回的。

如果生成器内部没有定义 yield 关键字，那么这个生成器被认为成空的。这种情况可能因为是循环进行没了，或者是没有满足 if/else 条件。



        


## Python 中 and 与 or 的有趣用法


Python中 if—else有多种写法，假设 a =10,b =20,取较大者。

最常规的写法是:
```
if a > b:
   c = a
else:
   c = b
```

稍微高级一点的写法：

```
c = a if a > b else b
```

再高级一点的用法就是用二维列表：

```
c = [a,b][a<b]
```
这种方法也比较好理解，Python比较运算符返回的是布尔值。

更高级的用法就是用and-or

```
c = (a > b and [a] or [b])[0]
```

这种方法如果你第一眼没看懂的话，那就是和我一样，基础知识不够扎实，如果你了解and和or的机制，瞬间就会读懂，更重要的是这种用法代码不仅更Pythonic，而且效率会更高。

在python中，and和or执行布尔逻辑运算，但是他们并不返回布尔值，而是返回参加比较的值之一。

在布尔上下文中，从左到又演算表达式的值，使用and的话，如果布尔上下文中所有值均为真，那么and返回最后一个值，如果布尔上下文某个值为假，则and返回第一个假值。

使用or的话，如果有一个值为真，则立刻返回该值；如果两个均为假的的话，OR返回最后一个假值。

注意：or在布尔上下文中会一直进行表达式演算直到找到第一个真值，然后就会自动忽略剩余的比较值，很多语言都支持这种机制。

```
>>> 'a' and 'b'
'b'

>>> '' and 'b'
''

>>> 'a' and 'b' and 'c'
'c'

>>> '' or 'b'
'b'

>>> '' or [] or {}
{}

>>> 0 or 'a' or 'c'
'a'

>>> a = 'first'
>>> b = 'second'
>>> 1 and a or b
'first'
>>> (1 and a) or b
'first'
>>>0 and a or b
'second'
```

## 2.函数、模块、类

**from import as def pass lambda return class**


## 3.异常
**try except finally raise**

## 4.其他
**print del global with assert yield exec**

**4.1 globle**

当你在函数定义内声明变量的时候，它们与函数外具有相同名称的其他变量没有任何关系，即变量名称对于函数来说是 局部 的。这称为变量的 作用域 。所有变量的作用域是它们被定义的块，从它们的名称被定义的那点开始。


那么为什么我们要在这提到局部变量呢？bingo，聪明的你一下就猜到这个global就是用来定义全局变量的。也就是说如果你想要为一个在函数外定义的变量赋值，那么你就得告诉Python这个变量名不是局部的，而是 全局 的。我们使用global语句完成这一功能。没有global语句，是不可能为定义在函数外的变量赋值的。
eg.

**4.2 with**

**4.3 assert**

**4.4 yield**
[Python yieldz关键字小结](https://github.com/zshaolin/My-Python-Wikis/wiki/%23-yield-%E5%85%B3%E9%94%AE%E5%AD%97)

**4.5 exec**

官方文档对于exec的解释: "This statement supports dynamic execution of Python code."也就是说使用exec可以动态执行Python代码（也可以是文件）。

##后注



[1.python的exec、eval详解](http://www.mojidong.com/python/2013/05/10/python-exec-eval/)


[2.python 学习笔记 7 -- Python关键字总结](https://blog.csdn.net/longerzone/article/details/17607011)






















