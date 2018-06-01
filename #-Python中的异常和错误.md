

## 前言

异常处理在任何一门编程语言里都是值得关注的一个话题，良好的异常处理可以让你的程序更加健壮，清晰的错误信息更能帮助你快速修复问题。在Python中，和部分高级语言一样，使用了try/except/finally语句块来处理异常，如果你有其他编程语言的经验，实践起来并不难。

### 1. 什么是异常？
#### 1.1 错误

从软件方面来说，错误是语法或是逻辑上的。

语法错误指示程序结构上有错误，导致不能被解释器解释或编译器无法编译。这些些错误必须在程序执行前纠正。

当程序的语法正确后，剩下的就是逻辑错误了。逻辑错误可能是由于不完整或是不合法的输入所致；

在其它情况下，还可能是逻辑无法生成、计算、或是输出结果需要的过程无法执行。这些错误通常分别被称为域错误和范围错误。

当python检测到一个错误时，python解释器就会指出当前流已经无法继续执行下去。这时候就出现了异常。

#### 1.2 异常

对异常的最好描述是：它是因为程序出现了错误而在正常控制流以外采取的行为。

这个行为又分为两个阶段：首先是引起异常发生的错误，然后是检测（和采取可能的措施）阶段。

第一阶段是在发生了一个异常条件（有时候也叫做例外的条件）后发生的。

只要检测到错误并且意识到异常条件，解释器就会发生一个异常。引发也可以叫做触发，抛出或者生成。解释器通过它通知当前控制流有错误发生。

python也允许程序员自己引发异常。无论是python解释器还是程序员引发的，异常就是错误发生的信号。

当前流将被打断，用来处理这个错误并采取相应的操作。这就是第二阶段。

对于异常的处理发生在第二阶段，异常引发后，可以调用很多不同的操作。

可以是忽略错误（记录错误但不采取任何措施，采取补救措施后终止程序。）或是减轻问题的影响后设法继续执行程序。

所有的这些操作都代表一种继续，或是控制的分支。关键是程序员在错误发生时可以指示程序如何执行。

python用异常对象(exception object)来表示异常。遇到错误后，会引发异常。

如果异常对象并未被处理或捕捉，程序就会用所谓的回溯（traceback）终止执行

###2.异常处理


**几种处理异常的语法形式：**

**2.1 基础形式：**

try....except...else的语法：


try后的语句发生异常，执行第一个匹配该异常的except子句，如果没有匹配的except子句，异常将被递交到上层的try（如果是嵌套了try语句的话），或者到程序的最上层（没有嵌套try语句的话，程序将结束，此时由python程序默认的错误类型对异常进行匹配并打印出来）。

如果在try子句执行时没有发生异常，python将执行else语句后的语句。

**2.2 使用except而不带具体的异常类型**


```
try:
正常的操作
......................
except:
发生异常则执行此处代码
......................
else:
没有异常则执行此处代码
```
只要有任何异常就执行except下的代码，通常不这样用，因为这样我们不能看出来到底是出了什么错误。

**2.3 使用except，将多种异常类型放在一起**

```
try:
正常的操作
......................
except (Exception1, Exception2,...ExceptionN):
发生以上多个异常中的一个，执行这块代码
......................
else:
如果没有异常执行这块代码

```

except后面的异常信息只要出现一种，就执行后面的代码。




**2.4 raise主动提出异常**



**2.5 自定义异常**
python的异常分为两种. 

1、内建异常，就是python自己定义的异常。 

2、不够用，用户自定义异常， 

首先看看python的异常继承树 

```
BaseException
+-- SystemExit
+-- KeyboardInterrupt
+-- GeneratorExit
+-- Exception
   +-- NameError
   +-- ValueError
   +-- IOError
   +-- ImportError
+-- StopIteration...
+-- StandardError...
+-- Warning...
```

从Exception的层级结构来看，BaseException是最基础的异常类，Exception继承了它。BaseException除了包含所有的Exception外还包含了SystemExit，KeyboardInterrupt和GeneratorExit三个异常。

由此看来你的程序在捕获所有异常时更应该使用Exception而不是BaseException，因为另外三个异常属于更高级别的异常，合理的做法应该是交给Python的解释器处理。

```
#自定义异常
class LengthRequiredException(Exception):
    def __init__(self,length,minLength):
    Exception.__init__(self)
    self.length = length
    self.minLength = minLength
 #抛出自定义的异常
 
 l = [1,2,3,4,5]
 minLength = 6
 
 try:
     raise LengthRequiredException(len(1),minLength)
     except IndexError:
         print("index out of bounds")
     except LengthRequiredException as e:
         print("Length not fit : length is %d,required %d"(e.length,e.minLength))
  else:
      print("No exception was raised")
  finally:
      print("finally will be execute") 
```

**2.6 定义清理行为**


try 语句还有另一个可选的子句，目的在于定义在任何情况下都一定要执行的功能。

不管有没有发生异常，finally子句 在程序离开 try 后都一定会被执行。当 try 语句中发生了未被 except 捕获的异常（或者它发生在 except 或 else 子句中），在 finally 子句执行完后它会被重新抛出。 try 语句经由 break ，continue 或 return 语句退 出也一样会执行 finally 子句。


在真实场景的应用程序中，finally 子句用于释放外部资源（文件 或网络连接之类的），无论它们的使用过程中是否出错。


**2.7 预定义清理行为**

有些对象定义了标准的清理行为，无论对象操作是否成功，不再需要该对象的时候就会起作用。以下示例尝试打开文件并把内容打印到屏幕上。

with 语句使得文件之类的对象可以 确保总能及时准确地进行清理。



##Python中常见的异常

NameError：尝试访问承恩未申明的变量

NameError 表示我们访问了一个没有初始化的变量. 在 Python 解释器的符号表没有找到那个另人讨厌的变量. 我们将在后面的两章讨论名称空间, 现在大家可以认为它们是连接名字和对象的”地址簿”就可以了. 任何可访问的变量必须在名称空间里列出. 访问变量需要由解释器进行搜索, 如果请求的名字没有在任何名称空间里找到, 那么将会生成一个 NameError异常.


ZeroDivisionError：除数为零

我们边的例子使用的是整数, 但事实上, 任何数值被零除都会导致一个 ZeroDivisionError 异常.

SyntaxError：Python 解释器语法错误

SyntaxError 异常是唯一不是在运行时发生的异常. 它代表 Python 代码中有一个不正确的结构, 在它改正之前程序无法执行. 这些错误一般都是在编译时发生, Python 解释器无法把你的脚本转化为 Python 字节代码. 当然这也可能是你导入一个有缺陷的模块的时候.

IndexError：请求的索引超出序列范围

KeyError：请求一个不存在的字典关键字

映射对象, 例如字典, 是依靠关键字(keys)访问数据值的. 如果使用错误的或是不存在的键请求字典就会引发一个 KeyError异常.

IOError：输入/输出错误

类似尝试打开一个不存在的磁盘文件一类的操作会引发一个操作系统输入/输出(I/O)错误. 任何类型的 I/O 错误都会引发 IOError 异常.

AttributeError：尝试访问未知的对象属性

我们在 myInst.hp 储存了一个值, 也就是实例 myInst 的 hp 属性. 属性被定义后, 我们可以使用熟悉的点/属性操作符访问它, 但如果是没有定义属性, 例如我们访问 hq 属性, 将导致一个 AttributeError 异常.


## 后注

[1.异常处理](http://www.pythondoc.com/pythontutorial3/errors.html)

[2.Python基础](https://songlee24.github.io/2014/08/19/python-basic-09/)
