# Python 文件操作

## Python中文件夹和文件的操作
   
我们经常会与文件和目录打交道，对于这些操作，python可以使用 os 及 shutill 模块，其中包含了很多操作文件和目录的函数。

　```os```可以执行简单的文件夹及文件操作，引入用```import os```，可用```help(os)```或是  ```dir(os)```查看其用法。注意有些函数在os模块中，有的是在```os.path```模块中。
　
　　shutil 模块提供了大量文件的高级操作，特别针对文件拷贝和删除。主要功能为目录和文件操作以及压缩操作。须引入 import shutil  ，具体 help。本文仅介绍移动、复制及删除.




```
# -*- coding: utf-8 -*-

import os
import shutil

#一、路径操作：判断、获取、删除

#1.得到当前工作目录，即当前Python脚本工作的目录路径：os.getcwd()

#2.返回指定目录下所有文件和目录名：os.listdir()

#3.判断给出路径是否真的存在：os.path.exists()

#4.删除多个目录：os.removedirs()
它只能删除空目录，如果目录里有内容则不会被删除。

#5.判断给出的路径是否是一个文件：os.path.isfile()

#6.判断给出的路径是否是一个目录：os.path.isdir()

#7.判断是否是绝对路径：os.path.isabs()

#8.返回一个路径的目录名和文件名：os.path.split()

#eg os.path.split('/home/swaroop/byte/code/poem.txt') 结果：('/home/swaroop/byte/code', 'poem.txt')  

#9.分离扩展名：os.path.splitext()

#10.获取路径名：os.path.dirname()

#11.获取文件名：os.path.basename()

#12.指示你正在是用的平台:os.name

对于Windows，它是'nt'，而对于Linux/Unix用户，它是'posix'  

#13.Linux下面的命令



#14.给出当前平台使用的终止符：os.linesep
Windows使用'\r\n'，Linux使用'\n'而Mac使用'\r'

#15.os.sep 自动根据系统选择分隔符

windows和linux的路径有点点不一样，windows是用 \\ 来分割的，linux是用 / 来分隔

#16.重命名：os.rename(old,new)

#17.创建多级目录：os.makedirs()

#18.创建单个目录:os.mkdir()

#19.获取文件属性：os.stat(file)

#20.修改文件权限与时间戳：os.chmod(path,mode)

#21.终止当前进程：os.exit()

#22.获取文件大小:os.path.getsize(filename)

```

文件操作：

  * ```os.mknod('test.txt')```
  
  * ```fp = open('test.txt',w)```
  直接打开一个文件，如果文件不存在则创建


## open()函数

open()函数用于打开一个文件，创建一个```file```对象，相关的方法才可以调用它进行读写。

open(name[,mode[,buffering]])

name--包含了一个你要访问的文件名称的字符串值

mode--mode决定了打开文件的模式：只读、写入、追加等。非强制，默认访问模式为只读(r)

buffering--如果设为0，不会有寄存。若取值1，访问文件时会寄存行。若设为大于1的整数，表示寄存去的的缓冲大小，如果取负值，缓冲区大小为默认。

```

r--以只读模式打开文件。文件指针会放在文件开头。默认模式
rb--以二进制格式打开文件用于只读。文件指针会放在文件开头。
r+--打开一个文件用于读写。文件指针将会放在文件开头。
rb+--以二进制格式打开一个文件用于读写。文件指针将会放在文件开头。
w--打开一个文件只用于写入。如果该文件已存在则打开文件，并从头开始编辑，即原文件被覆盖。文件不存在则创建一个新文件
wb--以二进制格式打开一个文件只用于写入。如果该文件已存在则打开文件，并从头开始编辑，即原文件被覆盖。文件不存在则创建一个新文件。
w+--打开一个文件用于读写。如果该文件已存在则打开文件，并从头开始编辑，即原文件被覆盖。文件不存在则创建一个新文件
wb+--以二进制格式打开一个文件用于读写。如果该文件已存在则打开文件，并从头开始编辑，即原文件被覆盖。文件不存在则创建一个新文件。
a--打开一个文件用于追加。如果该文件已存在，文件指针将会放在文件的结尾。也就是说，新的内容将会被写入到已有内容之后。如果该文件不存在，创建新文件进行写入。
a+--打开一个文件用于读写。如果该文件已存在，文件指针将会放在文件的结尾。文件打开时会是追加模式。如果该文件不存在，创建新文件用于读写。
ab+--以二进制格式打开一个文件用于追加。如果该文件已存在，文件指针将会放在文件的结尾。如果该文件不存在，创建新文件用于读写。
```


## file对象方法


* 1.file.read([size])
size未指定则返回整个文件，如果文件大小>2倍内存则要问题，f.read()读到文件尾时返回""(空字串)

* 2.file.readline() 返回一行
* 3.file.readlines([size]) 返回包含size行的列表，size未指定则返回全部行。
* 4.for line in f: print(line) 通过迭代器访问
* 5.f.write(“hello\n”) 如果要写入字符串以外的数据，先将其他转换为字符串。
* 6.f.tell() 返回一个整数，表示当前文件指针的位置（就是文件头的比特数）
* 7.f.seek()
* 8.f.close()


## 目录操作
```
* 1.os.mkdir() 创建目录
* 2.复制文件
   shutil.copyfile("oldfile","newfile") oldfile和newfile只能是文件
   shutil.copy("oldfile","newfile")     只能是文件夹
* 3.复制文件夹
   shutil.copytree("olddir","newdir")  olddir与newdir都只能是目录，且newdir必须不存在
* 4.os.rename("oldname","newname") 文件或目录都使用这条命令
* 5.移动文件（目录）
   shutil.move("old","new")
* 6.os.remove("file") 删除文件
* 7.删除目录
   os.rmdir("dir") 只能删除空目录
   shutil.rmtree("dir") 空目录、有内容目录均可以删除
* 8.转换目录
   os.chdir("path") 换路径
   
```

### 实例

将文件夹下所有图片名称加上'_once-ler'

读取文件夹内所有图片

```
# -*- coding:utf-8 -*-
import re
import os
import time


# str.split(string)分割字符串
# '连接符'.join(list) 将列表组成字符串

def file_changename(filepath):
    global picnum
    file_path = os.path.split(filepath)  # 分割出目录与文件
    lists = file_path[1].split('.')  # 分割出文件与文件扩展名
    file_ext = lists[-1]  # 取出后缀名(列表切片操作)
    img_ext = ['bmp', 'jpeg', 'gif', 'psd', 'png', 'jpg']
    if file_ext in img_ext:
        os.rename(filepath, file_path[0] + '/' + lists[0] + '_once-ler.' + file_ext)
        picnum += 1


def change_name(path):
    if not os.path.isdir(path) and not os.path.isfile(path):
        return False
    elif os.path.isfile(path):
        file_changename(path)
    elif os.path.isdir(path):
        for x in os.listdir(path):
            print
            'os.path.join(path,x): ', os.path.join(path, x)
            file_changename(os.path.join(path, x))
            # os.path.join()在路径处理上很有用


if __name__ == '__main__':
    img_dir = 'D:\\hello\\capture'
    print
    img_dir
    img_dir = img_dir.replace('\\', '/')
    print
    img_dir
    start = time.time()
    print
    start
    picnum = 0
    change_name(img_dir)
    spenttime = time.time() - start
    print('程序运行耗时:%0.2f' % (spenttime))
    print('总共处理了 %s 张图片' % (picnum))

```


## 参考资料

* 1.[Python 文件操作](https://blog.csdn.net/wirelessqa/article/details/7974531)
* 2.[Python 文件夹及文件操作](https://www.cnblogs.com/feeland/p/4463682.html)
