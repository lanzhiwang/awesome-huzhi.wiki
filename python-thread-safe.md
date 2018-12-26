`线程安全`就是多线程访问时，采用了加锁机制，当一个线程访问该类的某个数据时，进行保护，其他线程不能进行访问直到该线程读取完，其他线程才可使用。不会出现数据不一致或者数据污染。

`线程不安全`就是不提供数据访问保护，有可能出现多个线程先后更改数据造成所得到的数据是脏数据

Python实现线程安全的方法
1. Lock 对象
2. Rlock 对象
3. 信号量和有边界的信号量
4. 事件
5. queue 模块
6. threading.local()

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-

from threading import Thread
from threading import local

mydata = local()

mydata.number = 42
print mydata.number  # 42
print mydata.__dict__  # {'number': 42}

mydata.__dict__.setdefault('widgets', [])
print mydata.widgets  # []

log = []

def f():
    print mydata.__dict__  # {}
    items = mydata.__dict__.items()
    print items  # []
    items.sort()
    log.append(items)
    mydata.number = 11
    log.append(mydata.number)

thread = Thread(target=f)
thread.start()
thread.join()
print log  # [[], 11]

print mydata.number  # 42

```



```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-

from threading import Thread
from threading import local

mydata = local()

mydata.number = 42
# print mydata.number  # 42
# print mydata.__dict__  # {'number': 42}

mydata.__dict__.setdefault('widgets', [])
# print mydata.widgets  # []

log = []

def f():
    print mydata.__dict__  # {} {'color': 'red'}
    items = mydata.__dict__.items()
    print items  # [] [('color', 'red')]
    items.sort()
    log.append(items)
    mydata.number = 11
    log.append(mydata.number)

thread = Thread(target=f)
thread.start()
thread.join()
# print log  # [[], 11]

# print mydata.number  # 42

class MyLocal(local):
    number = 2

    def __init__(self, **kw):
        self.__dict__.update(kw)
        print self.__dict__  # {'color': 'red'}

    def squared(self):
        return self.number ** 2

mydata = MyLocal(color='red')
print mydata.number  # 2
print mydata.color  # red
del mydata.color
print mydata.squared()  # 4

log = []
thread = Thread(target=f)
thread.start()
thread.join()
print log  # [[('color', 'red')], 11]
print mydata.number  # 2
# print mydata.color  # AttributeError: 'MyLocal' object has no attribute 'color'

class MyLocal(local):
    __slots__ = 'number'

print '****************' * 10
mydata = MyLocal()
mydata.number = 52
mydata.color = 'blue'
print mydata.number  # 52
print mydata.color  # blue

thread = Thread(target=f)
thread.start()
thread.join()
print mydata.number  # 11
del mydata

```

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-

from threading import Thread
from werkzeug.local import Local

request_global = '123'
request_local = '456'

locals = Local()
locals.request = '789'

class MyThread(Thread):
    def run(self):
        global request_global
        request_global = 'abc'

        request_local = 'def'

        locals.request = 'ghi'

        print 'child thread request: ', request_global  # child thread request:  abc
        print 'child thread request: ', request_local  # child thread request:  def
        print 'child thread request: ', locals.request  # child thread request:  ghi

mythread = MyThread()
mythread.start()
mythread.join()

print 'main thread request: ', request_global  # main thread request:  abc
print 'main thread request: ', request_local  # main thread request:  456
print 'main thread request: ', locals.request  # main thread request:  789

```