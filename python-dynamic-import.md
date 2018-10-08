## 与模块相关的系统变量
* sys.path
* sys.modules

## 动态导入的方法

#### 方法一：
```python
# 使用内置的 __import__() 函数

name = 'requests'
aa = __import__(name)
r= aa.get('http://www.baidu.com')
print(r.content)
```

#### 方法二：
```python
# 使用 importlib 模块

import importlib
name = "requests"
aa = importlib.import_module(name)
res = aa.get('http://www.baidu.com')
print(res.content)
```

## 动态导入示例

