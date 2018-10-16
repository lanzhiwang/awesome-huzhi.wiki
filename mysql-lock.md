#### 读锁

```bash
lock table tbl_name read;
flush table tbl_name;
...
unlock table;
```

#### 写锁

```bash
lock table tbl_name write;
flush table tbl_name;
...
flush table tbl_name;
unlock table;
```

#### 使用全局变量锁表
```bash
flush table with read lock;
set global read_only=on;
...
set global read_only=off;
unlock tables;
```

