sys.path
sys.modules

name = 'requests'

aa = __import__(name)

r= aa.get('http://www.baidu.com')

print(r.content)


import importlib

name="requests"

aa=importlib.import_module(name)

res = aa.get('http://www.baidu.com')

print(res.content)

