# 前言

要使用with 语句,首先要明白上下文管理器这个概念，有了上下文管理器，with语句才能工作。

下面是一组与上下文管理器和with语句有关的概念。

上下文管理协议（Context Management Protocol）：包含```__enter__()```和```__exit__()```,支持该协议的对象要实现这两个方法。

上下文管理器（context Manager）：支持上下文管理协议的对象，这种对象实现了```__enter__```和```__exit__```方法。上下文管理器定义执行with语句时要建立的运行时上下文，负责执行with语句块上下文中的进入与退出操作。通常使用with语句调用上下文管理器，也可以通过直接调用其方法来使用。

运行时上下文（runtime contex）：有上下文管理器创建，通过上下文管理器```__enter__```和```__exit__```方法实现，```__enter()```方法在语句体执行前进入运行时上下文，```__exit__```在语句体执行完之后从运行时上下文退出。with语句支持运行时上下文概念。

上下文表达式（context expression）：with 语句中跟在关键字with之后的表达式，该表达式要返回一个上下文表达对象。

语句体（with-bady）：with语句包裹起来的代码块，在执行语句体之前会调用上下文管理器的 __enter__() 方法，执行完语句体之后会执行__exit__() 方法。


# 1.with 语句是什么

with 语句适用于对资源进行访问的场合，确保不管使用过程中是否发生异常都会执行必要的“清理”操作，释放资源，比如文件使用后自动关闭／线程中锁的自动获取和释放等。


有一些任务，可能事先需要设置，事后做清理工作。对于这种场景，Python的with语句提供了一种非常方便的处理方式。一个很好的例子是文件处理，你需要获取一个文件句柄，从文件中读取数据，然后关闭文件句柄。

如果不用with 语句戴拿如下；

```
file = open("/tmp/foo.txt")
data = file.read()
file.close()
```

这里有两个问题：
1.可能忘记关闭文件句柄
2.文件读取数据发生异常，没有进行任何处理

下面是处理异常的加强版本：

```
try:
    f = open("xxx")
except:
    print("fail to open")
    exit(-1)
try:
    do something
except:
    do something
finally:
    f.close()
```

虽然这段代码运行良好，但是太冗长了。这个时候就是with一展身手的时候了。除了有更优雅的语法，with还可以很好的处理上下文环境产生的异常。

下面是with版的代码：

```
with open('/tmp/foo.txt') as file:
    data = file.read()
```

2.with 如何工作？


  紧跟with后面的语句被求值后，返回对象的```__enter__()```方法被调用，这个方法的返回值将被赋值给as后面的变量。当with后面的代码块全部被执行后，将调用前面返回对象的```__exit__()```方法。
  
  下面的例子可以具体说明with如何工作：
  
  ```
  #!/usr/bin/env python
  #with_example01.py
  
  class Sameple:
      def __enter__(self):
          print("In __enter__()")
          return "Foo"
      def __exit__(self,type,value,trace):
          print("In __exit__()")
  def get_sample():
      return Sameple()
  with get_sample() as sample:
      print("sample:",sample)
  ```
  
  代码输出结果如下：
  
  ```
  In __enter__()
  sample: Foo
  In __exit__()
  ```

正如你看到的：

1.```__enter__```方法被执行

2.```__enter__()```方法返回的值——这个例子中是```Foo```，赋值给变量```sample```.

3.执行代码块，打印变量```sample```的值为```Foo```

4.```__exit__```方法被调用


```with```真正强大之处在于它可以处理异常。你可能已经注意到```Sample```类的```__exit__```方法有三个参数```val```,```type```,```trace```。这些参数在异常处理中相当有用。我们来改一下代码，看看具体如何工作。

```
#!/usr/bin/env python
# with_example02.py
class Sample:
    def __enter__(self):
        return self
    def __exit__(self, type, value, trace):
        print "type:", type
        print "value:", value
        print "trace:", trace
    def do_something(self):
        bar = 1/0
        return bar + 10
with Sample() as sample:
    sample.do_something()
```

这个例子中，```with```后面的```get_sample()```变成了Sample()。这没有任何关系，只要紧跟```with```后面的语句所返回的对象有```__enter__()```和```__exit__```方法即可。此例中，Sameple()的```__enter__()```方法返回新创建的```Sample```对象，并赋值给变量```sample```.

代码执行后：
```
bash-3.2$ ./with_example02.py
type: <type 'exceptions.ZeroDivisionError'>
value: integer division or modulo by zero
trace: <traceback object at 0x1004a8128>
Traceback (most recent call last):
  File "./with_example02.py", line 19, in <module>
    sample.do_something()
  File "./with_example02.py", line 15, in do_something
    bar = 1/0
ZeroDivisionError: integer division or modulo by zero
```
实际上，在```with```后面的代码块抛出任何异常时，```__exit__()```方法被执行。正如例子所示，异常抛出时与之关联的```type```，```value```和```stack trace```传给``` __exit__() ```方法，因此抛出的ZeroDivisionError异常被打印出来了。开发库时，清理资源，关闭文件等等操作，都可以放在```__exit__ ```方法当中。

另外，```__exit__``` 除了用于tear things down，还可以进行异常的监控和处理，注意后几个参数。要跳过一个异常，只需要返回该函数True即可。

下面的样例代码跳过了所有的TypeError，而让其他异常正常抛出。

```
def __exit__(self, type, value, traceback):
    return isinstance(value, TypeError)
```

上文说了 ```__exit__``` 函数可以进行部分异常的处理，如果我们不在这个函数中处理异常，他会正常抛出，这时候我们可以这样写（python 2.7及以上版本，之前的版本参考使用contextlib.nested这个库函数）：

```
try:
    with open( "a.txt" ) as f :
        do something
except xxxError:
    do something about exception
```

总之，```with-as```表达式极大的简化了每次写```finally```的工作，这对保持代码的优雅性是有极大帮助的。

如果有多个项，我们可以这么写：

```
with open("x.txt") as f1, open('xxx.txt') as f2:
    do something with f1,f2
```

因此，Python的```with语句```是提供一个有效的机制，让代码更简练，同时在异常产生时，清理工作更简单。





## 后注

* 1.[Python 的 with用法](https://blog.csdn.net/bitcarmanlee/article/details/52745676)
* 2.[浅谈 Python 的 with 语句](https://www.ibm.com/developerworks/cn/opensource/os-cn-pythonwith/index.html)





















