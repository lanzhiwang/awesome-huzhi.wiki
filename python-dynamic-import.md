## 与模块相关的系统变量
* sys.path
* sys.modules

## 动态导入的方法

#### 方法一：
```python
name = 'requests'

aa = __import__(name)

r= aa.get('http://www.baidu.com')

print(r.content)
```

#### 方法二：
```python
import importlib

name="requests"

aa=importlib.import_module(name)

res = aa.get('http://www.baidu.com')

print(res.content)
```
