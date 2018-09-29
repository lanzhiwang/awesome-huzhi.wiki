# Python Tips

### 启动下载服务器
```
$ cd /tmp  # 进入要下载文件所在目录
$ python -m SimpleHTTPServer
Serving HTTP on 0.0.0.0 port 8000 ...

$ python3 -m http.server  # python3
```

### 将字符串转为json
```
$ echo '{"job":"developer", "name":"lanzhiwang"}' | python -m json.tool 
{
    "job": "developer",
    "name": "lanzhiwang"
}
$ 
```
