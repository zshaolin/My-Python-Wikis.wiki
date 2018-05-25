

为了理解什么是yield，你必须理解什么是生成器，在理解生成器之前，让我们先走进迭代。

* 迭代、可迭代、迭代器
迭代（iteration）与可迭代（iterable）

> 迭代是一种操作，可迭代是对象的一种特性。

很多数据都是「容器」；它们包含很多其他类型的元素。实际使用容器的时候，我们常常需要逐个获取其中的元素，逐个获取元素的过程就是「迭代」。


```
>>> mylist = [1,2,3]
>>> for i in mylist:
    print(i)
1
2
3
```

如果我们可以从一个对象中，逐个地获取元素，那么我们就说这个对象是「可迭代的」。

Python的顺序类型，都是可迭代的（list、tuple、string）。其余包括 dict、set、file 都是可迭代的。对于用户自己实现的类型，如果提供了```__iter__()```和```__getitem__()```方法，那么该类的对象也是可迭代的。

迭代器（iterator）
> 迭代器是一种对象


迭代器抽象的是一个数据流，是只允许迭代一次的对象。对迭代器不断调用next()方法，则可以依次获取下一个元素；当迭代器中没有元素时，调用next()方法会抛出stopIteration异常。迭代器```__iter__()```方法返回迭代器本身，因此迭代器也是可以迭代的。

迭代器协议（iterator protocol）
> 迭代器协议指的是容器类需要包含一个特殊方法

如果一个容器类提供了```__iter__()```方法，并且该方法能返回一个能够逐个访问容器内所有元素的迭代器，则我们说该容器实现了迭代器协议。

python中的迭代器协议和python中的for循环是紧密相连的。

```
for x in something:
    print(x)
```

**Python处理 for 循环时，首先会调用内建函数 iter（something），它实际上会调用something.__iter__()，返回 something 对应的迭代器。而后 for 循环会调用内建函数 next（）
作用在迭代器上，获取迭代器的下一个元素，并赋值给x，此后python才开始执行循环体。**
 
 * 生成器、yield表达式
 
 **生成器函数和生成器**
 
 
 > 生成器函数是一种特殊的函数，生成器则是特殊的迭代器。
 
 如果一个函数包含yield表达式，那么它是一个生成器函数；调用它会返回一个特殊的迭代器，成为生成器。
 
 ```
 def func():
     return 1
 
 def gen():
     yield 1
     
print(type(func)) #<class 'function'>
print(type(gen)) #<class 'function'>
 
print(type(func()))#<class 'int'>
print(type(gen())) #<class 'generator'>
``` 

如上、生成器 ```gen```看起来和普通函数没有太大区别。仅只是将```return```换成了```yiled```.用```type()```函数打印二者的类型也能发现，```func```和```gen```都是函数。然而，二者返回值
的类型就不同了。```func()```是一个```int```类型的对象；而```gen()```是一个迭代器对象。

```yield```表达式

如前所述，如果一个函数定义中包含```yield```表达式，那么该函数是一个生成器（而非普通函数）。实际上，```yield```仅能用于定义生成器函数。

与普通函数不同，生成器函数被调用后，其函数体内的代码不会立即执行，而是返回一个生成器。当返回的生成器调用成员方法时，相应的生成器函数中的代码才会执行。


```
def square():
    for x in range(4):
        yield x**2
square_gen = square()
for x in square_gen:
    print(x)
```


前面说到， ```for``` 循环会调用```iter()```函数，获取一个生成器；而后调用```next()```函数，将生成器中的下一个值赋值给```x```;再执行循环体。因此，上述```for```循环基本等价于：


``` 
geniter = square_gen.__iter__()
while Ture:
    x = geniter.next()#Python 3 是 __next__()
    print(x)
```



注意到，```square```是一个生成器函数；作为它的返回值，```square_gen```已经是一个迭代器；迭代器的``__iter__()```返回它自己。因此```geniter```对应的生成器函数，即是```square```.

每次执行到```x = geniter.next()```时，```square```函数会从上次暂停的位置开始，一直执行到下一个```yield```表达式，将```yield```关键字后的表达式列表返回给调用者，并再次暂停。

## 后注
来自[Python 中的黑暗角落（一）：理解 yield 关键字](https://liam0205.me/2017/06/30/understanding-yield-in-python/)


