# Python内置函数

## 数学运算

* 1.abs(x) 

x--数值表达式，可以是整数、浮点数、复数

函数返回x的绝对值，如果是复数则返回它的大小（模）


* 2.divmod() 返回两个数值的商和余数，第一个值是商，第二个值是余数。

将除数和余数运算结合起来，返回一个包含商和余数的元组(a/b,a%b)

```
>>>divmod(7,2)
(3,1)
>>>divmod(8,2)
(4,0)

```
* 3.max()返回可迭代对象中元素的最大值或所有参数的最大值,参数可为序列


* 4.min() 返回可迭代对象中元素的最小值或所有参数的最小值，参数可为序列。

* 5.pow(x,y[,z])
返回以x为底，y为指数的幂。如果给出z值，该函数就计算x的y次幂值被z取模的值


* 6.round(x,[,n]) 对浮点数进行四舍五入求值,如给出n值则代表保留n位精度, 默认值为0.


* 7.sum(iterable[,start]) 
对元素类型是数值的可迭代对象中的每个元素求和

iteratle--可迭代对象，如列表，元组、集合

start--指定相加的参数，默认为0.

```
>>>sum([0,1,2])
3
>>>sum([0,1,2,3,4],2) # 列表计算总和后再加2
12
```


## 类型转换

* 1.bool() 

将给定参数转换为布尔类型，如果没有参数，返回False

bool 是int的子类，bool()方法返回的是Ture或False

```
>>>bool()
False
>>>bool(0)
False
>>>bool(1)
Ture
>>>bool(2)
Ture
```



* 2.int(x,base=10)

将一个字符串或者数字转换为整型

x--字符串或数字

base--进制数，默认十进制

返回整型数据

```
>>>int()  #不传入参数时，得到结果0
0

>>>int(3)
3

>>>int(3.6)
3

```

* 3.float(x) 

将整数和字符串转换为浮点数，返回浮点数。

x--整数或字符串

* 4.complex(real[,imag])

用于创建一个值为real + imag*j 的复数或者转化一个字符串或数为复数。如果第一个参数为字符串，则不用指定第二个参数。

real--int,long,float或字符串；
imag--int,long,float;

返回一个复数。

```
>>>complex(1,2)
(1+2j)
>>>complex(1)
(1+0j)
>>>complex("1")
(1+0j)
>>>complex("1+2j") #注意这个地方在“+”号两边不能有空格，也就是不能写成“1 + 2j”，否则会报错。
(1+2j)

```

* 5.str(object='') 返回一个对象的字符串表现形式（给用户）

将对象转换为适于人阅读的形式。

object--对象

返回一个对象的string格式。

```
>>> s = 'RUNOOB'
>>> str(s)
'RUNOOB'

>>>dic = {'runoob':'runoob.com','google':'google.com'}
>>>str(dic)
"{'runoob':'runoob.com','google':'google.com'}"
```




* 6.bytearry([source[,encoding[,errors]]]) 根据传入的参数创建一个新的字节数组

返回一个新字节数组，这个数组的元素是可变的，并且每个元素的值范围：0<=x<256


如果 source 为整数，则返回一个长度为 source 的初始化数组；

如果 source 为字符串，则按照指定的 encoding 将字符串转换为字节序列；

如果 source 为可迭代类型，则元素必须为[0 ,255] 中的整数；

如果 source 为与 buffer 接口一致的对象，则此对象也可以被用于初始化 bytearray。

如果没有输入任何参数，默认就是初始化数组为0个元素。

```

>>>>>>bytearraybytearray(())
 bytearraybytearray((bb''''))
>>>  >>> bytearraybytearray(([[11,,22,,33]]))
 bytearraybytearray((bb''\x\x0101\x\x0202\x\x0303''))
>>>  >>> bytearraybytearray((''runoobrunoob'', , ''utf-8utf-8''))
 bytearraybytearray((bb''runoobrunoob''))
>>> >>>
```

* 7.bytes([source[, encoding[, errors]]]) 根据传入的创建一个新的不可变字节数组
返回一个新的bytes对象，该对象是一个0<=x<=256区间内的整数不可变序列，它是 bytearray 的不可变版本。

如果 source 为整数，则返回一个长度为 source 的初始化数组；

如果 source 为字符串，则按照指定的 encoding 将字符串转换为字节序列；

如果 source 为可迭代类型，则元素必须为[0 ,255] 中的整数；

如果 source 为与 buffer 接口一致的对象，则此对象也可以被用于初始化 bytearray。

返回一个新的 bytes 对象

```
>>>a = bytes([1,2,3,4])
>>> a
b'\x01\x02\x03\x04'
>>> type(a)
<class 'bytes'>
>>>
>>> a = bytes('hello','ascii')
>>>
>>> a
b'hello'
>>> type(a)
<class 'bytes'>
>>>
```


* 8.memoryview(object) 


返回给定参数的内存查看对象(Momory view)。

所谓内存查看对象，是指对支持缓冲区协议的数据进行包装，在不需要复制对象基础上允许Python代码访问。

object--对象

返回元组列表



* 9.ord(c) 返回Unicode字符对应的整数

是 chr() 函数（对于8位的ASCII字符串）或 unichr() 函数（对于Unicode对象）的配对函数，它以一个字符（长度为1的字符串）作为参数，返回对应的 ASCII 数值，或者 Unicode 数值，如果所给的 Unicode 字符超出了你的 Python 定义范围，则会引发一个 TypeError 的异常。

c--字符

返回值是对应的十进制整数




* 10.chr(i) 返回整数所对应的Unicode字符

chr() 用一个范围在 range（256）内的（就是0～255）整数作参数，返回一个对应的字符。

i--可以是10进制也可以是16进制形式的数字

返回值是当前整数对应的ascii字符。

* 11.bin(x) 将整数转换为2进制字符串


bin() 返回一个整数 int 或者长整数 long int 的二进制表示。

x--int或long int数字

返回字符串

* 12.oct(x) 将整数转换为8进制数字符串

oct(x) 函数将一个整数转换成8进制字符串。

x--整数

返回八进制字符串


* 13.hex() 将整数转换为16进制字符串

hex() 函数用于将10进制整数转换成16进制，以字符串形式表示。

* 14.tuple(seq) 根据传入的参数创建一个新的元组
tuple 函数将列表转换为元组。

seq--要转换为元组的序列

* 15.list()

list() 方法用于将元组转换为列表。

注：元组与列表是非常类似的，区别在于元组的元素值不能修改，元组是放在括号中，列表是放于方括号中。


* 16.dict()用于创建一个字典

语法

```
dict(**kwarg)
dict(mapping,**kwarg)
dict(iterable,**kwarg)
```
**kwarg--关键字
mapping--元素容器
iterable--可迭代对象

```
>>>dict()  #创建空字典
{}

>>>dict(a='a',b='b',c='c') #传入关键字
{'a':'a','b':'b','c':'c'}

>>>dict(zip(['one','two','three'],[1,2,3])) #映射函数方式来构造字典
{‘three’：3，‘two’：2，‘one’：1}

>>>dict([('one',1),('two',2),('three',3)]) #可迭代对象方式来构造字典
{‘three’：3，‘two’：2，‘one’：1}
```




* 17.set(iterable)

set() 函数创建一个无序不重复元素集，可进行关系测试，删除重复数据，还可以计算交集、差集、并集等。

iterable--可迭代对象
返回新的集合对象



* 18.frozenset(iterable) 根据传入的参数创建一个新的不可变集合



frozenset() 返回一个冻结的集合，冻结后集合不能再添加或删除任何元素。

iterable--可迭代的对象、比如列表、字典、元组等

返回新的frozenset对象，如果不提供参数，默认会生成空集合



* 19.enumerate(sequence,[start=0]) 根据可迭代对象创建枚举对象


enumerate() 函数用于将一个可遍历的数据对象(如列表、元组或字符串)组合为一个索引序列，同时列出数据和数据下标，一般用在 for 循环当中。

sequence--一个序列、迭代器或其他支出迭代的对象

start--下标起始位置

返回enumerate(枚举)对象。

```
>>>seasons = ['spring'、‘summer’、‘fall’、‘winter’]
>>>list(enumerate(seasons))
[(0，‘spring’)、（1，‘summer’）、（2，‘fall’）、（3，‘winter’）]

>>>list(enumerate(seasons,start=1)) #标号从1开始
[(1,‘spring’),(2,'summer'),(3,'fall'),(4,'winter')]

```

```
# 普通for循环
>>>i=0
>>>seq=['one','two','three']
>>>for element inseq:
    print(i,seq(i))
    i +=1
0 one
1 two
2 three
```

```
#for循环使用enumerate
>>>seq = ['one','two','three']
>>>for i,element in enumerate(seq):
    print(i,seq(i))
0 one
1 two
2 three
```




* 20.range()

Python3 range() 函数返回的是一个可迭代对象（类型是对象），而不是列表类型， 所以打印的时候不会打印列表。

Python3 list() 函数是对象迭代器，可以把range()返回的可迭代对象转为一个列表，返回的变量类型为列表。

Python2 range() 函数返回的是列表。



range(stop)

range(start,stop[,step])



start: 计数从 start 开始。默认是从 0 开始。例如range（5）等价于range（0， 5）;

stop: 计数到 stop 结束，但不包括 stop。例如：range（0， 5） 是[0, 1, 2, 3, 4]没有5

step：步长，默认为1。例如：range（0， 5） 等价于 range(0, 5, 1)



* 21.iter(object[,sentinel]) 根据传入的参数创建一个新的可迭代对象
iter()函数用来生成迭代器

object--支持迭代的集合对象

sentinel--如果传递了第二个参数，则参数 object 必须是一个可调用的对象（如，函数），此时，iter 创建了一个迭代器对象，每次调用这个迭代器对象的__next__()方法时，都会调用 object。

返回一个迭代器对象。第一个参数的解释非常不同，取决于第二个参数的存在。如果没有第二个参数，对象必须是支持迭代协议(iter()方法)的集合对象，或者它必须支持序列协议(getitem()方法，该方法从0开始)，如果它不支持这两种协议，那么就会出现TypeError。如果第二个参数是哨兵，那么对象必须是可调用对象。在本例中创建的迭代器将调用对象，不为它的next()方法调用任何参数;如果返回的值等于哨兵，则停止迭代，否则将返回值。 
参见迭代器类型。 

iter()第二种形式的一个有用的应用程序是读取文件的行，直到到达某个行为止。下面的例子读取一个文件，直到readline()方法返回一个空字符串:

```
with open('mydata.txt') as fp:
    for line in iter(fp.readline, ''):
        process_line(line)
```



* 22.slice() 根据传入的参数创建一个新的切片对象


slice() 函数实现切片对象，主要用在切片操作函数里的参数传递。

slice(stop)

slice(start, stop[, step])

start -- 起始位置

stop -- 结束位置

step -- 间距

返回一个切片对象

```
>>>myslice = slice(5)    # 设置截取5个元素的切片
>>> myslice
slice(None, 5, None)
>>> arr = range(10)
>>> arr
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
>>> arr[myslice]         # 截取 5 个元素
[0, 1, 2, 3, 4]

```


* 23.super(type[,object-or-type]) 根据传入的参数创建一个新的子类和父类关系的代理对象


super() 函数是用于调用父类(超类)的一个方法。

super 是用来解决多重继承问题的，直接用类名调用父类方法在使用单继承的时候没问题，但是如果使用多继承，会涉及到查找顺序（MRO）、重复调用（钻石继承）等种种问题。

MRO 就是类的方法解析顺序表, 其实也就是继承父类方法时的顺序表。

Python3.x 和 Python2.x 的一个区别是: Python 3 可以直接使用 super().xxx 代替 super(Class, self).xxx :

Python3.x 实例：

```
class A:
    pass
class B(A):
    def add(self,x):
    super().add(x)
```

Python2.x 实例：

```

class A(object):   # Python2.x 记得继承 object
    pass
class B(A):
    def add(self, x):
        super(B, self).add(x)
```



```
#!/usr/bin/python
# -*- coding: UTF-8 -*-
 
class FooParent(object):
    def __init__(self):
        self.parent = 'I\'m the parent.'
        print ('Parent')
    
    def bar(self,message):
        print ("%s from Parent" % message)
 
class FooChild(FooParent):
    def __init__(self):
        # super(FooChild,self) 首先找到 FooChild 的父类（就是类 FooParent），然后把类B的对象 FooChild 转换为类 FooParent 的对象
        super(FooChild,self).__init__()    
        print ('Child')
        
    def bar(self,message):
        super(FooChild, self).bar(message)
        print ('Child bar fuction')
        print (self.parent)
 
if __name__ == '__main__':
    fooChild = FooChild()
    fooChild.bar('HelloWorld')
```


```
Parent
Child
HelloWorld from Parent
Child bar fuction
I'm the parent.
```


* 24.object() 创建一个新的object对象



## 序列操作

* 1.all(iterable) 判断每个可迭代对象的每个元素是否都为ture值


all() 函数用于判断给定的可迭代参数 iterable 中的所有元素是否都为 TRUE，如果是返回 True，否则返回 False。

元素除了是 0、空、FALSE 外都算 TRUE。

iterable--元组或列表

如果iterable的所有元素不为0、''、False或者iterable为空，all(iterable)返回True，否则返回False；

注意：空元组、空列表返回值为True，这里要特别注意。


```
def all(iterable):
    for element in iterable:
        if not element:
            return False
    return True
```

* 2.any() 判断可迭代对象的元素是否有为ture值的元素。

any() 函数用于判断给定的可迭代参数 iterable 是否全部为 False，则返回 False，如果有一个为 True，则返回 True。

元素除了是 0、空、FALSE 外都算 TRUE。


* 3.filter(function,iterable) 使用指定方法过滤可迭代对象的元素。


filter() 函数用于过滤序列，过滤掉不符合条件的元素，返回由符合条件元素组成的新列表。

该接收两个参数，第一个为函数，第二个为序列，序列的每个元素作为参数传递给函数进行判，然后返回 True 或 False，最后将返回 True 的元素放到新列表中。

function--判断函数
iterable--可迭代对象

返回值为一个新列表




* 4.map(function,iterable) 使用指定方法去作用传入的每个可迭代对象的元素，生成新的可迭代对象。


map() 会根据提供的函数对指定序列做映射。

第一个参数 function 对参数序列中的每一个元素调用 function 函数，返回包含每次 function 函数返回值的新列表。
function--函数

iterable--一个或多个序列

Python 2.x 返回列表。

Python 3.x 返回迭代器。

```
>>>def square(x) :            # 计算平方数
       return x ** 2

>>> map(square, [1,2,3,4,5])   # 计算列表各个元素的平方
[1, 4, 9, 16, 25]
>>> map(lambda x: x ** 2, [1, 2, 3, 4, 5])  # 使用 lambda 匿名函数
[1, 4, 9, 16, 25]
 
# 提供了两个列表，对相同位置的列表数据进行相加
>>> map(lambda x, y: x + y, [1, 3, 5, 7, 9], [2, 4, 6, 8, 10])
[3, 7, 11, 15, 19]
```




* 5.next(iterator[,default]) 返回可迭代对象的下一个元素值


next() 返回迭代器的下一个项目。

iterator -- 可迭代对象
default -- 可选，用于设置在没有下一个元素时返回该默认值，如果不设置，又没有下一个元素则会触发 StopIteration 异常。

```

#!/usr/bin/python
# -*- coding: UTF-8 -*-
 
# 首先获得Iterator对象:
it = iter([1, 2, 3, 4, 5])
# 循环:
while True:
    try:
        # 获得下一个值:
        x = next(it)
        print(x)
    except StopIteration:
        # 遇到StopIteration就退出循环
        break
```



* 6.reversed(seq) 反转序列生成新的可迭代对象

reversed 函数返回一个反转的迭代器。


seq -- 要转换的序列，可以是 tuple, string, list 或 range。


```
#!/usr/bin/env python3
 
# 字符串
seqString = 'Runoob'
print(list(reversed(seqString)))
 
# 元组
seqTuple = ('R', 'u', 'n', 'o', 'o', 'b')
print(list(reversed(seqTuple)))
 
# range
seqRange = range(5, 9)
print(list(reversed(seqRange)))
 
# 列表
seqList = [1, 2, 4, 3, 5]
print(list(reversed(seqList)))
```
* 7.sorted(iterable，key=None,reverse=False) 对所有可迭代对象进行排序，返回一个新的列表。


sort 与 sorted 区别：

sort 是应用在 list 上的方法，sorted 可以对所有可迭代的对象进行排序操作。

list 的 sort 方法返回的是对已经存在的列表进行操作，而内建函数 sorted 方法返回的是一个新的 list，而不是在原来的基础上进行的操作。

iterable -- 可迭代对象。
key -- 主要是用来进行比较的元素，只有一个参数，具体的函数的参数就是取自于可迭代对象中，指定可迭代对象中的一个元素来进行排序。
reverse -- 排序规则，reverse = True 降序 ， reverse = False 升序（默认）

返回重新排序的列表

以下实例展示了 sorted 的最简单的使用方法：

```
>>>sorted([5, 2, 3, 1, 4])
[1, 2, 3, 4, 5]                      # 默认为升序
```

你也可以使用 list 的 list.sort() 方法。这个方法会修改原始的 list（返回值为None）。通常这个方法不如sorted()方便-如果你不需要原始的 list，list.sort()方法效率会稍微高一些。

```
>>>a=[5,2,3,1,4]
>>> a.sort()
>>> a
[1,2,3,4,5]
```

另一个区别在于list.sort() 方法只为 list 定义。而 sorted() 函数可以接收任何的 iterable。


```
>>>sorted({1: 'D', 2: 'B', 3: 'B', 4: 'E', 5: 'A'})
[1, 2, 3, 4, 5]
```
利用key进行倒序排序

```
>>>example_list = [5, 0, 6, 1, 2, 7, 3, 4]
>>> result_list = sorted(example_list, key=lambda x: x*-1)
>>> print(result_list)
[7, 6, 5, 4, 3, 2, 1, 0]
>>>
```

要进行反向排序，也通过传入第三个参数 reverse=True：

```
>>>example_list = [5, 0, 6, 1, 2, 7, 3, 4]
>>> sorted(example_list, reverse=True)
[7, 6, 5, 4, 3, 2, 1, 0]
```



* 8.zip(iterable，···) 聚合传入的每个迭代器中相同位置的元素，返回一个新的元组类型迭代器。

zip() 函数用于将可迭代的对象作为参数，将对象中对应的元素打包成一个个元组，然后返回由这些元组组成的列表。

如果各个迭代器的元素个数不一致，则返回列表长度与最短的对象相同，利用 * 号操作符，可以将元组解压为列表。

iterable--一个或多个·1迭代器

返回元组列表

```
>>>a = [1,2,3]
>>> b = [4,5,6]
>>> c = [4,5,6,7,8]
>>> zipped = zip(a,b)     # 打包为元组的列表
[(1, 4), (2, 5), (3, 6)]
>>> zip(a,c)              # 元素个数与最短的列表一致
[(1, 4), (2, 5), (3, 6)]
>>> zip(*zipped)          # 与 zip 相反，可理解为解压，返回二维矩阵式
[(1, 2, 3), (4, 5, 6)]
```

## 对象操作

* 1.help([object]) 返回对象的帮助信息


help() 函数用于查看函数或模块用途的详细说明。

```

>>>help('sys')             # 查看 sys 模块的帮助
……显示帮助信息……
 
>>>help('str')             # 查看 str 数据类型的帮助
……显示帮助信息……
 
>>>a = [1,2,3]
>>>help(a)                 # 查看列表 list 帮助信息
……显示帮助信息……
 
>>>help(a.append)          # 显示list的append方法的帮助
……显示帮助信息……
```
* 2.dir() 返回对象或者当前作用域内的属性列表。

dir() 函数不带参数时，返回当前范围内的变量、方法和定义的类型列表；带参数时，返回参数的属性、方法列表。如果参数包含方法__dir__()，该方法将被调用。如果参数不包含__dir__()，该方法将最大限度地收集参数信息。


* 3.id() 用于获取对象的内存地址。


* 4.hash() 获取对象的哈希值
用于获取取一个对象（字符串或者数值等）的哈希值。


* 5.type(name,bases,dict) 返回对象的类型，或根据传入的参数创建一个新的类型。

type() 函数如果你只有第一个参数则返回对象的类型，三个参数返回新的类型对象。

isinstance() 与 type() 区别：

type() 不会认为子类是一种父类类型，不考虑继承关系。

isinstance() 会认为子类是一种父类类型，考虑继承关系。

如果要判断两个类型是否相同推荐使用 isinstance()。

name--类的名称

bases--基类的元组

dict--字典，类内定义的命名空间变量

一个参数返回对象类型, 三个参数，返回新的类型对象。


```
# 一个参数实例
>>> type(1)
<type 'int'>
>>> type('runoob')
<type 'str'>
>>> type([2])
<type 'list'>
>>> type({0:'zero'})
<type 'dict'>
>>> x = 1          
>>> type( x ) == int    # 判断类型是否相等
True
 
# 三个参数
>>> class X(object):
...     a = 1
...
>>> X = type('X', (object,), dict(a=1))  # 产生一个新的类型 X
>>> X
<class '__main__.X'>
```


```
class A:
    pass
 
class B(A):
    pass
 
isinstance(A(), A)    # returns True
type(A()) == A        # returns True
isinstance(B(), A)    # returns True
type(B()) == A        # returns False
```

* 6.len() 返回对象的长度 

len() 方法返回对象（字符、列表、元组等）长度或项目个数。




* 7.ascii() 返回对象的可打印表字符串的表现方式


* 8.format() 格式化显示值

Python2.6 开始，新增了一种格式化字符串的函数 str.format()，它增强了字符串格式化的功能。

基本语法是通过 {} 和 : 来代替以前的 % 。

format 函数可以接受不限个参数，位置可以不按顺序。

```

>>>"{} {}".format("hello", "world")    # 不设置指定位置，按默认顺序
'hello world'
 
>>> "{0} {1}".format("hello", "world")  # 设置指定位置
'hello world'
 
>>> "{1} {0} {1}".format("hello", "world")  # 设置指定位置
'world hello world'
```
也可以设置参数：

```
#!/usr/bin/python
# -*- coding: UTF-8 -*-
 
print("网站名：{name}, 地址 {url}".format(name="菜鸟教程", url="www.runoob.com"))
 
# 通过字典设置参数
site = {"name": "菜鸟教程", "url": "www.runoob.com"}
print("网站名：{name}, 地址 {url}".format(**site))
 
# 通过列表索引设置参数
my_list = ['菜鸟教程', 'www.runoob.com']
print("网站名：{0[0]}, 地址 {0[1]}".format(my_list))  # "0" 是必须的
```

也可以向 str.format() 传入对象：

```
#!/usr/bin/python
# -*- coding: UTF-8 -*-
 
class AssignValue(object):
    def __init__(self, value):
        self.value = value
my_value = AssignValue(6)
print('value 为: {0.value}'.format(my_value))  # "0" 是可选的
```


**数字格式化**

```

>>> print("{:.2f}".format(3.1415926));
3.14

```

* 9.var() 返回当前作用域内局部变量和其值组成的字典，或者返回对象的属性列表。

vars() 函数返回对象object的属性和属性值的字典对象。

返回对象object的属性和属性值的字典对象，如果没有参数，就打印当前调用位置的属性和属性值 类似 locals()。

## 反射操作

* 1.```__import__``` 动态导入模块
__import__(name[, globals[, locals[, fromlist[, level]]]]) 函数用于动态加载类和函数 。

如果一个模块经常变化就可以使用 __import__() 来动态载入。

返回元组列表



* 2.isinstance 判断对象是否是类或者类型元组中任意类元素的实例。


isinstance(object, classinfo) 函数来判断一个对象是否是一个已知的类型，类似 type()

object -- 实例对象。

classinfo -- 可以是直接或间接类名、基本类型或者由它们组成的元组。


如果对象的类型与参数二的类型（classinfo）相同则返回 True，否则返回 False。

```
>>>a = 2
>>> isinstance (a,int)
True
>>> isinstance (a,str)
False
>>> isinstance (a,(str,int,list))    # 是元组中的一个返回 True
True
```



* 3.issubclass 判断类是否是另外一个类或者类型元组中任意类元素的子类.

issubclass() 方法用于判断参数 class 是否是类型参数 classinfo 的子类。


* 4.hasattr 检查对象是否含有属性。


hasattr(object, name) 函数用于判断对象是否包含对应的属性。

object -- 对象。
name -- 字符串，属性名。




* 5.getattr() 获取对象的属性值

getattr(object, name[, default]) 函数用于返回一个对象属性值。

object -- 对象。
name -- 字符串，对象属性。
default -- 默认返回值，如果不提供该参数，在没有对应属性时，将触发 AttributeError。

返回对象属性值


```
>>>class A(object):
...     bar = 1
... 
>>> a = A()
>>> getattr(a, 'bar')        # 获取属性 bar 值
1
>>> getattr(a, 'bar2')       # 属性 bar2 不存在，触发异常
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'A' object has no attribute 'bar2'
>>> getattr(a, 'bar2', 3)    # 属性 bar2 不存在，但设置了默认值
3
>>>
```

* 6.setattr(object, name, value) 设置对象的属性值


setattr 函数对应函数 getatt()，用于设置属性值，该属性必须存在。

object -- 对象。
name -- 字符串，对象属性。
value -- 属性值。






* 7.delattr(object, name) 删除对象的属性

delattr 函数用于删除属性。

delattr(x, 'foobar') 相等于 del x.foobar。

object -- 对象。
name -- 必须是对象的属性。



* 8.callable(object) 检查对象是否可以被调用



callable() 函数用于检查一个对象是否是可调用的。如果返回True，object仍然可能调用失败；但如果返回False，调用对象ojbect绝对不会成功。

对于函数, 方法, lambda 函式, 类, 以及实现了 __call__ 方法的类实例, 它都返回 True。


可调用返回 True，否则返回 False。






## 变量操作

* 1.globals()  返回当前作用于内全局变量和其值组成的字典

globals() 函数会以字典类型返回当前位置的全部全局变量。


* 2.locals() 返回当前作用域内的局部变量和其值组成的字典

locals() 函数会以字典类型返回当前位置的全部局部变量。


## 交互操作

* 1.print(*objects, sep=' ', end='\n', file=sys.stdout) 向标准输出对象打印输出


objects -- 复数，表示可以一次输出多个对象。输出多个对象时，需要用 , 分隔。

sep -- 用来间隔多个对象，默认值是一个空格。

end -- 用来设定以什么结尾。默认值是换行符 \n，我们可以换成其他字符串。

file -- 要写入的文件对象。

```
>>>print(1)  
1  
>>> print("Hello World")  
Hello World  
 
>>> a = 1
>>> b = 'runoob'
>>> print(a,b)
1 runoob
 
>>> print("aaa""bbb")
aaabbb
>>> print("aaa","bbb")
aaa bbb
>>> 
 
>>> print("www","runoob","com",sep=".")  # 设置间隔符
www.runoob.com

```

* 2.input() 读取用户输入值


Python3.x 中 input() 函数接受一个标准输入数据，返回为 string 类型。

Python2.x 中 input() 相等于 eval(raw_input(prompt)) ，用来获取控制台的输入。

raw_input() 将所有输入作为字符串看待，返回字符串类型。而 input() 在对待纯数字输入时具有自己的特性，它返回所输入的数字的类型（ int, float ）。




注意：input() 和 raw_input() 这两个函数均能接收 字符串 ，但 raw_input() 直接读取控制台的输入（任何类型的输入它都可以接收）。而对于 input() ，它希望能够读取一个合法的 python 表达式，即你输入字符串的时候必须使用引号将它括起来，否则它会引发一个 SyntaxError 。

除非对 input() 有特别需要，否则一般情况下我们都是推荐使用 raw_input() 来与用户交互。

注意：python3 里 input() 默认接收到的是 str 类型。




raw_input() 将所有输入作为字符串看待

```
>>>a = raw_input("input:")
input:123
>>> type(a)
<type 'str'>              # 字符串
>>> a = raw_input("input:")
input:runoob
>>> type(a)
<type 'str'>              # 字符串
>>>
```


input() 需要输入 python 表达式

```
>>>a = input("input:")
input:123                  # 输入整数
>>> type(a)
<type 'int'>               # 整型
>>> a = input("input:")    
input:"runoob"           # 正确，字符串表达式
>>> type(a)
<type 'str'>             # 字符串
>>> a = input("input:")
input:runoob               # 报错，不是表达式
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "<string>", line 1, in <module>
NameError: name 'runoob' is not defined
<type 'str'>
```



## 文件操作

* 1.open(name[, mode[, buffering]]) 使用指定的模式和编码打开文件，返回文件读写对象


python open() 函数用于打开一个文件，创建一个 file 对象，相关的方法才可以调用它进行读写。



name : 一个包含了你要访问的文件名称的字符串值。

mode : mode 决定了打开文件的模式：只读，写入，追加等。所有可取值见如下的完全列表。这个参数是非强制的，默认文件访问模式为只读(r)。

buffering : 如果 buffering 的值被设为 0，就不会有寄存。如果 buffering 的值取 1，访问文件时会寄存行。如果将 buffering 的值设为大于 1 的整数，表明了这就是的寄存区的缓冲大小。如果取负值，寄存区的缓冲大小则为系统默认。






## 编译执行

* 1.compile() 将字符串编译为代码或者AST对象，使之能够通过exec语句来执行或者eval进行求值
* 2.eval() 执行动态表达式求值
* 3.exec() 执行动态语句块
* 4.repr() 返回一个对象的字符串表现形式（给解释器）

repr() 函数将对象转化为供解释器读取的形式。

## 装饰器

* 1.property 标示属性的装饰器
* 2.classmethod 标示方法为类方法的装饰器
* 3.staticmethod 表示方法为静态方法的装饰器


