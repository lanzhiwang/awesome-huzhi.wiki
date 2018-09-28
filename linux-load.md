
```bash
[root@node246 ~]# cat /proc/cpuinfo | grep "physical id" | sort | uniq | wc -l
2
[root@node246 ~]# 
[root@node246 ~]# cat /proc/cpuinfo | grep "cpu cores" | uniq
cpu cores	: 10
[root@node246 ~]# 
[root@node246 ~]# cat /proc/cpuinfo | grep "processor" | wc -l
40
[root@node246 ~]# 
[root@node246 ~]# uptime
 14:36:21 up 21 days, 19:36,  1 user,  load average: 0.06, 0.04, 0.00
[root@node246 ~]# 
```