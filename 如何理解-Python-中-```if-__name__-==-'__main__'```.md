# 如何理解 Python 中 ```if __name__ == '__main__'```

## 前言

一个python的文件有两种使用的方法，第一是直接作为脚本执行，第二是import到其他的python脚本中被调用（模块重用）执行。因此```if __name__ == 'main': ```的作用就是控制这两种情况执行代码的过程，在```if __name__ == 'main': ```下的代码只有在第一种情况下（即文件作为脚本直接执行）才会被执行，而import到其他脚本中是不会被执行的。

举例如下：

* 创建 test.py,在文件中输入以下内容并保存

```
print("I'm the first")

if __name__ == "__main__":
    print("I'm the second")
```
* 直接执行 test.py,结果如下：

```
>>> python test.py
I'm the first
I'm the second
```

由此可见，直接执行test.py脚本的时候，```if __name__ == "__main__"```前后的语句都被执行了。

然后在同一文件夹新建名称为import_test.py的脚本，只输入代码：

```
import test
```
然后执行 import_test.py 脚本，输出结果如下：

```
>>> python import_test.py
I'm the first.
```

则只输出了第一行字符串，即```if __name__ == "__main__"```之前的语句被执行了，之后的没有。

## 运行原理

每个python模块（python文件，也就是此处的test.py和import_test.py）都包含内置的变量__name__,当模块
被直接执行时，```__name__```等于当前执行文件名称（包含了后缀.py）；如果import到其他模块中，则```__name__```等于模块名称（不包含后缀.py），而```__main__```等于当前执行文件的名称（包含了后缀.py），所有只有当模块被直接执行时，```__name__ == '__main__'```的结果才为真。

让我们在代码中将```__name__```打印出来，更直观的了解一下上面所说。
在test.py文件中添加 ```print(__name__)```

```
print("I'm the first")
print(__name__)

if __name__ == "__main__":
    print("I'm the second")
```

然后直接运行脚本test.py,我们可以根据上面的推理猜想```__name__```打印出来的结果是```__main__```

```
>>> python test.py
I'm the first.
__main__
I'm the second.
```

再执行 import_test.py,

```
>>> python import_test.py
I'm the first.
test
```
此时，test.py中```__name__```变量值为test，不满足```__name__ == '__main__'```的条件，所以后面的代码无法执行。

## 程序入口

对于C，C++,以及完全面向对象的编程语言Java，C#等语言，就像进房子之前必须经过门一样，这些程序的运行都需要一个程序入口；C、C++都需要一个 main 函数作为程序入口，程序的运行会从 main 函数开始；而Java、C#必须要有一个包含Main方法的类，作为程序入口。

而Python则不同，作为脚本语言，它不需要像编译型语言那样先将程序编译成二进制文件再运行，而是动态的逐行解释运行。也就是从脚本第一行开始运行，没有统一的入口。

一个Python源码文件（.py）除了可以被直接运行外，还可以作为模块（也就是库），被其他.py文件导入。不管是直接运行还是被导入，.py文件的最顶层代码都会被运行（Python用缩进来区分代码层次），而当一个.py文件作为模块被导入时，我们可能不希望一部分代码被运行。




## 后注
* 1. [if __name__ == "__main__"的详细解析](http://www.dengfeilong.com/post/60.html)

* 2. [如何简单地理解Python中的if __name__ == '__main__'](https://blog.csdn.net/yjk13703623757/article/details/77918633)