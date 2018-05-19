# Python中类、实例、类属性、实例属性、类方法（@classmethod）与私有类方法、实例方法、静态方法（@staticmethod）






## 类与实例

首先我们需要明确“类”和“实例”到底是什么。用生活中的概念来说，“类”就是从个体中抽象出来的总体，比如张三、李四等都是个体，我们可以抽象出“人”这个概念来代表他们所有；同理“猫”这个概念，可以用来代表你家的那只白猫，我家的那只黑猫，世上所有的猫。这里的“人”，“猫”就是“类”，而具体的个体就是“类”的“实例”“。

在编程的语言环境中，”类“（class）是面向对象编程（Object-oriented programming，缩写：OOP）这一编程思想的核心概念。它包含着一些数据和可以操纵处理这些数据的方法。

返回我们熟悉的例子，比如“猫”这个类，它具有一些特点或者说属性：1.有毛，2.会喵喵叫，3.喜欢小鱼干；这是所有猫都有的属性，所以我们称这些为“类属性”；

在Python语言中我们对类的定义用的是这样的形式：

```
class Cat(object):
```
"class" 关键字用来声明我们创建了一个类，”Cat“是类的名字，我们对这个类进行实例化，访问类属性、调用类方法都会用到它，默认首字母需要大写；括号里的 object 表示新定义的这个类需要从 object 类里面继承它的一系列属性，”继承“的概念我们后面再细讲，大意是在 object类 里面能用的属性和方法 Cat类 也能直接用，不需要再重新定义。如果Cat没有从其他类继承属性的话，也可以不写，object类 是 python中所有类的来源，把它写上总是没错的。

##类属性与私有类属性

下面我们添加上“类属性”：

```
class Cat(object):
    yell = “miaomiao”
    Favored_Food = fish
     # 定义私有属性,私有属性在类外部无法直接进行访问
    __weight = 0
```
“类属性”的作用相当于对这个类的一些基本参数做出定义，对哪些参数做出定义可以自己选，比如对于猫，我们可以预先把猫的叫声，猫喜欢吃的食物，定义在类属性中，在需要的时候将它们调出来。对类属性的访问有两种方式：

* 1.用类访问类属性

```
>>> Cat.yell
miaomiao    
```

* 2.对类进行实例化后，用实例进行访问

```
>>> p = Cat()
>>> p.yell
miaomiao
```
>小知识点: 私有属性
>
>在python代码中，为了让代码结构更加严谨，形式更加简洁，更加稳定不易出错，在定义类的时候,"__weight"两个下划线开头，声明该属性为私有，不能在类的外部被使用或直接访问；在类内部的方法中使用时  self.__weight
>也就是说上面的两种类属性的访问方法，对”__weight“均不起作用。
>私有方法 也有同样的限制


#实例属性与私有实例属性

举例来讲，“实例属性”是将猫这个类实例化为一只具体的猫后，这只具体的猫具有的属性；通常情况下，实例属性比类属性更多，也就是说实例需要增加更多的参数，比如我们为了将这只猫了解得更彻底，会要求知道猫的名字（Name），眼睛颜色（Eye_Color），毛色（Coat_Color），重量(weight)，年龄(age)等；实例属性可能会与类属性同名，这种情况下实例属性的值会取代类属性的值，比如这只猫 "Favored_Food = milk"的话，访问”Favored“属性取的值是”milk“，而不是”fish“

```
>>> p = Cat()
>>> p.Favored_Food
milk
```
>知识点
>实例属性取值覆盖类属性值  涉及到python中

python语言中使用的是”__init__()“这个方法。

将属性赋值给实例，可以一项一项的操作：

```
>>> p = Cat()
>>> p.Name = "domi"
>>> p.Eye_Color = "blue"
```

更简便的一种方法是用 ”__init__“ 方法，具体方式如下：



```
class Cat(object):
    yell = miaomiao
    Favored_Food = fish
    
    def __init__(self,n,a,b,c,w,h):
        self.name = n
        self.Coat_Color = a
        self.Eye_color = b
        self.Favored_Food = c
        # 私有实例属性
        self.__weight = w
        self.__age = h 
```
  关键字”def“在类中用来定义可以调用的方法，双下划线开头表明此方法在类以外不能调用和访问；第一个参数”self“是一个符号，用来代表实例，就是文件名与文件的关系，实例是文件，self就是文件名。通俗来讲。init方法的作用就是对类进行实例化的时候，自动将一些参数配置好。具体使用方法如下
  
```
p = Cat('domi','white','blue','milk',6,0.5)
```
self参数不用管，然后后面的参数一次赋上，这样一次性的给这只猫增加了六个属性，非常方便，这样增加上去的属性，就称之为实例属性。

类不能访问实例属性，只有实例能访问实例属性

#普通实例方法与私有实例方法

下面我们继续对类进行构造：

```
class Cat(object):
    yell = miaomiao
    Favored_Food = fish
    
    def __init__(self,n,a,b,c,w,h):
        self.name = n
        self.Coat_Color = a
        self.Eye_color = b
        self.Favored_Food = c
        # 私有实例属性
        self.__weight = w
        self.__age = h 
        
        
   # 私有实例方法
    def __foo(self):
        print('执行私有实例方法')

    # 实例方法默认self为参数
    def speak(self):
        self.number = 22856
        print("%s 说: 我 %d 岁。" %(self.name,self.age))
        self.__foo()     
        
        
```


#普通类方法与私有类方法


```

    # 私有类方法
    @classmethod
    def __classfoo(cls):
        print('执行私有类方法')
    
    # 类方法默认类做参数
    @classmethod
    def classRun(cls):
        print("gogogo")
        cls.__classfoo()
```

类方法用”@classmethod“作为修饰符，第一个参数用cls，cls 表示的是类本身。定义类方法的原因在于，我们有时候要对类本身进行一些操作，比如对类进行



实例方法只能被实例对象调用，静态方法(由@staticmethod装饰的方法)、类方法(由@classmethod装饰的方法)，可以被类或类的实例对象调用。


方法是绑定了类（类方法）或对象（实例方法，其实类也是对象）的函数，调用这些方法时会把绑定的对象作为函数的第一个参数。而静态方法完全就是普通函数，没有绑定任何对象。重写函数的__get__方法就能自己指定绑定哪个对象。函数也是对象，类也是对象。类和函数都是一种可调用对象。类会在调用时返回一个新对象，这个新对象会以类中定义的一些方法和属性作为模板。



#静态方法与普通方法

```
    # 静态方法
    @staticmethod
    def staticfunc():
        print('staticFuc')

    # 普通方法(会报没有参数的错误但是不影响执行)
    def function():
        print('normalFunction')
```


* @staticmethod 修饰的方法函数与普通的类外函数一样，为什么不直接使用普通函数？

  @staticmethod 是把函数嵌入到类中的一种方式，函数属于类，同时表明函数不需要访问这个类，通过子类的继承覆盖，能更好的继承代码。


##后注
* 1.[廖雪峰：面向对象编程](https://www.liaoxuefeng.com/wiki/0014316089557264a6b348958f449949df42a6d3a2e542c000/0014318645694388f1f10473d7f416e9291616be8367ab5000)
* 2.[知乎：什么是面向对象编程思想](https://www.zhihu.com/question/31021366)
* 3.[维基百科：面向对象编程]()
* 4.[如何理解Python类与对象](https://www.zhihu.com/question/27699413)
* 5.[Python 中的 classmethod 和 staticmethod 有什么具体用途](https://www.zhihu.com/question/20021164)





