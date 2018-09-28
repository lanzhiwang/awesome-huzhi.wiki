## Linux运维常见工具
* dmesg
* FIO
* free
* iostat
* ipert
* mpstat
* nmon
* pidstat
* sar
* top
* uptime
* vmstat
* gdb
* mtrace
* strace
* fdisk


了解Linux服务器

CPU
ubuntu@mongos-01:~$ cat /proc/cpuinfo | grep "physical id" | sort | uniq | wc -l
4
ubuntu@mongos-01:~$ cat /proc/cpuinfo | grep "cpu cores" | uniq
cpu cores    : 1
ubuntu@mongos-01:~$ cat /proc/cpuinfo | grep "processor" | wc -l
4
ubuntu@mongos-01:~$

内存
ubuntu@mongos-01:~$ free -m
             total       used       free     shared    buffers     cached
Mem:         16049        394      15654          6          0         35
-/+ buffers/cache:        359      15689
Swap:            0          0          0
ubuntu@mongos-01:~$
ubuntu@mongos-01:~$ free
             total       used       free     shared    buffers     cached
Mem:      16434204     394772   16039432       6772        860      36076
-/+ buffers/cache:     357836   16076368
Swap:            0          0          0
ubuntu@mongos-01:~$

硬盘
ubuntu@mongos-01:~$ sudo fdisk -l

Disk /dev/vda: 42.9 GB, 42949672960 bytes
4 heads, 32 sectors/track, 655360 cylinders, total 83886080 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk identifier: 0x0007a9ec

   Device Boot      Start         End      Blocks   Id  System
/dev/vda1   *        2048    83886079    41942016   83  Linux

Disk /dev/vdb: 107.4 GB, 107374182400 bytes
16 heads, 63 sectors/track, 208050 cylinders, total 209715200 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk identifier: 0x00000000

Disk /dev/vdb doesn't contain a valid partition table
ubuntu@mongos-01:~$
ubuntu@mongos-01:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            7.9G   12K  7.9G   1% /dev
tmpfs           1.6G  372K  1.6G   1% /run
/dev/vda1        40G  2.9G   35G   8% /
none            4.0K     0  4.0K   0% /sys/fs/cgroup
none            5.0M     0  5.0M   0% /run/lock
none            7.9G     0  7.9G   0% /run/shm
none            100M     0  100M   0% /run/user
ubuntu@mongos-01:~$
ubuntu@mongos-01:~$ iostat -d -x -k 1 5
Linux 3.13.0-92-generic (mongos-01)     07/30/2016     _x86_64_    (4 CPU)

Device:         rrqm/s   wrqm/s     r/s     w/s    rkB/s    wkB/s avgrq-sz avgqu-sz   await r_await w_await  svctm  %util
vda               0.02     5.20    6.05    6.49    95.99    45.69    22.59     0.21   16.38    0.42   31.25   7.18   9.00
vdb               0.02     0.00    0.15    0.00     0.69     0.00     9.08     0.00    0.37    0.37    0.00   0.37   0.01

Device:         rrqm/s   wrqm/s     r/s     w/s    rkB/s    wkB/s avgrq-sz avgqu-sz   await r_await w_await  svctm  %util
vda               0.00     0.00    0.00    1.00     0.00     8.00    16.00     0.00    4.00    0.00    4.00   4.00   0.40
vdb               0.00     0.00    0.00    0.00     0.00     0.00     0.00     0.00    0.00    0.00    0.00   0.00   0.00

Device:         rrqm/s   wrqm/s     r/s     w/s    rkB/s    wkB/s avgrq-sz avgqu-sz   await r_await w_await  svctm  %util
vda               0.00     0.00    0.00    1.00     0.00     4.00     8.00     0.00    4.00    0.00    4.00   4.00   0.40
vdb               0.00     0.00    0.00    0.00     0.00     0.00     0.00     0.00    0.00    0.00    0.00   0.00   0.00

Device:         rrqm/s   wrqm/s     r/s     w/s    rkB/s    wkB/s avgrq-sz avgqu-sz   await r_await w_await  svctm  %util
vda               0.00    17.00    0.00    2.00     0.00    76.00    76.00     0.89    4.00    0.00    4.00 446.00  89.20
vdb               0.00     0.00    0.00    0.00     0.00     0.00     0.00     0.00    0.00    0.00    0.00   0.00   0.00

Device:         rrqm/s   wrqm/s     r/s     w/s    rkB/s    wkB/s avgrq-sz avgqu-sz   await r_await w_await  svctm  %util
vda               0.00     0.00    0.00    0.00     0.00     0.00     0.00     1.00    0.00    0.00    0.00   0.00 100.00
vdb               0.00     0.00    0.00    0.00     0.00     0.00     0.00     0.00    0.00    0.00    0.00   0.00   0.00

ubuntu@mongos-01:~$
ubuntu@mongos-01:/var/lib$ du -sh /var/lib/mongodb/
699M    /var/lib/mongodb/
ubuntu@mongos-01:/var/lib$
ubuntu@mongos-01:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            7.9G   12K  7.9G   1% /dev
tmpfs           1.6G  372K  1.6G   1% /run
/dev/vda1        40G  2.9G   35G   8% /
none            4.0K     0  4.0K   0% /sys/fs/cgroup
none            5.0M     0  5.0M   0% /run/lock
none            7.9G     0  7.9G   0% /run/shm
none            100M     0  100M   0% /run/user
ubuntu@mongos-01:~$ cd /
ubuntu@mongos-01:/$ sudo du -cks * | sort -rn | head -n 3
du: cannot access ‘proc/4427/task/4427/fd/4’: No such file or directory
du: cannot access ‘proc/4427/task/4427/fdinfo/4’: No such file or directory
du: cannot access ‘proc/4427/fd/4’: No such file or directory
du: cannot access ‘proc/4427/fdinfo/4’: No such file or directory
^C
ubuntu@mongos-01:/$ dd if=/dev/zero of=/swapfile bs=1024 count=65536
ubuntu@mongos-01:/$ dd if=rhe140.img of=/dev/fd0 bs=10k
ubuntu@mongos-01:/$ dd if=mtplinux-3.02.68-1-rhe14.i686 of=/dev/fd0 bs=10k
ubuntu@mongos-01:/$ dd if=/dev/cdrom of=/root/cd1.iso
ubuntu@mongos-01:/$ mkisofs

平均负载
ubuntu@mongos-01:/$ uptime
 06:43:03 up 50 min,  1 user,  load average: 0.28, 0.37, 0.29
ubuntu@mongos-01:/$ w
 06:43:06 up 50 min,  1 user,  load average: 0.26, 0.36, 0.29
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
ubuntu   pts/0    192.168.11.152   06:30    5.00s  0.05s  0.00s w
ubuntu@mongos-01:/$ top
top - 06:43:14 up 51 min,  1 user,  load average: 0.24, 0.35, 0.29
Tasks: 120 total,   1 running, 119 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.4 us,  0.3 sy,  0.0 ni, 97.1 id,  2.3 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem:  16434204 total,   399044 used, 16035160 free,     2244 buffers
KiB Swap:        0 total,        0 used,        0 free.    38196 cached Mem

  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND                                                                                                                                                                                                 
    1 root      20   0   33508   2844   1476 S   0.0  0.0   0:01.12 init                                                                                                                                                                                                     
    2 root      20   0       0      0      0 S   0.0  0.0   0:00.00 kthreadd                                                                                                                                                                                                 
    3 root      20   0       0      0      0 S   0.0  0.0   0:00.00 ksoftirqd/0                                                                                                                                                                                             
    5 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 kworker/0:0H                                                                                                                                                                                             
    7 root      20   0       0      0      0 S   0.0  0.0   0:00.60 rcu_sched                                                                                                                                                                                               
    8 root      20   0       0      0      0 S   0.0  0.0   0:00.16 rcuos/0                                                                                                                                                                                                 
    9 root      20   0       0      0      0 S   0.0  0.0   0:00.14 rcuos/1                                                                                                                                                                                                 
   10 root      20   0       0      0      0 S   0.0  0.0   0:00.24 rcuos/2                                                                                                                                                                                                 
   11 root      20   0       0      0      0 S   0.0  0.0   0:00.14 rcuos/3                                                                                                                                                                                                 
   12 root      20   0       0      0      0 S   0.0  0.0   0:00.00 rcu_bh                                                                                                                                                                                                   
   13 root      20   0       0      0      0 S   0.0  0.0   0:00.00 rcuob/0                                                                                                                                                                                                 
   14 root      20   0       0      0      0 S   0.0  0.0   0:00.00 rcuob/1                                                                                                                                                                                                 
   15 root      20   0       0      0      0 S   0.0  0.0   0:00.00 rcuob/2                                                                                                                                                                                                 
   16 root      20   0       0      0      0 S   0.0  0.0   0:00.00 rcuob/3                                                                                                                                                                                                 
   17 root      rt   0       0      0      0 S   0.0  0.0   0:00.04 migration/0                                                                                                                                                                                             
   18 root      rt   0       0      0      0 S   0.0  0.0   0:00.01 watchdog/0                                                                                                                                                                                               
   19 root      rt   0       0      0      0 S   0.0  0.0   0:00.01 watchdog/1                                                                                                                                                                                               
   20 root      rt   0       0      0      0 S   0.0  0.0   0:00.01 migration/1                                                                                                                                                                                             
   21 root      20   0       0      0      0 S   0.0  0.0   0:00.00 ksoftirqd/1                                                                                                                                                                                             
   22 root      20   0       0      0      0 S   0.0  0.0   0:00.00 kworker/1:0                                                                                                                                                                                             
   23 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 kworker/1:0H                                                                                                                                                                                             
   24 root      rt   0       0      0      0 S   0.0  0.0   0:00.01 watchdog/2                                                                                                                                                                                               
   25 root      rt   0       0      0      0 S   0.0  0.0   0:00.01 migration/2                                                                                                                                                                                             
   26 root      20   0       0      0      0 S   0.0  0.0   0:00.00 ksoftirqd/2                                                                                                                                                                                             
   27 root      20   0       0      0      0 S   0.0  0.0   0:00.00 kworker/2:0                                                                                                                                                                                             
   28 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 kworker/2:0H                                                                                                                                                                                             
   29 root      rt   0       0      0      0 S   0.0  0.0   0:00.01 watchdog/3                                                                                                                                                                                               
   30 root      rt   0       0      0      0 S   0.0  0.0   0:00.02 migration/3                                                                                                                                                                                             
   31 root      20   0       0      0      0 S   0.0  0.0   0:00.01 ksoftirqd/3                                                                                                                                                                                             
   32 root      20   0       0      0      0 S   0.0  0.0   0:00.00 kworker/3:0                                                                                                                                                                                             
   33 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 kworker/3:0H                                                                                                                                                                                             
   34 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 khelper                                                                                                                                                                                                 
   35 root      20   0       0      0      0 S   0.0  0.0   0:00.00 kdevtmpfs                                                                                                                                                                                               
   36 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 netns                                                                                                                                                                                                   
   37 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 writeback                                                                                                                                                                                               
   38 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 kintegrityd                                                                                                                                                                                             
   39 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 bioset                                                                                                                                                                                                   
   41 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 kblockd                                                                                                                                                                                                 
   42 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 ata_sff                                                                                                                                                                                                 
   43 root      20   0       0      0      0 S   0.0  0.0   0:00.00 khubd                                                                                                                                                                                                   
   44 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 md                                                                                                                                                                                                       
   45 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 devfreq_wq                                                                                                                                                                                               
   46 root      20   0       0      0      0 S   0.0  0.0   0:00.04 kworker/0:1                                                                                                                                                                                             
   47 root      20   0       0      0      0 S   0.0  0.0   0:00.03 kworker/1:1                                                                                                                                                                                             
   49 root      20   0       0      0      0 S   0.0  0.0   0:00.00 khungtaskd                                                                                                                                                                                               
   50 root      20   0       0      0      0 S   0.0  0.0   0:00.00 kswapd0                                                                                                                                                                                                 
   51 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 vmstat                                                                                                                                                                                                   
   52 root      25   5       0      0      0 S   0.0  0.0   0:00.00 ksmd                                                                                                                                                                                                     
   54 root      20   0       0      0      0 S   0.0  0.0   0:00.00 fsnotify_mark                                                                                                                                                                                           
ubuntu@mongos-01:/$

综合参数
ubuntu@mongos-01:/$ vmstat 1 4
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  0      0 16032004   4792  38312    0    0    30    11  122  357  0  0 97  2  0
 0  0      0 16031996   4792  38312    0    0     0     0  497 1403  1  0 99  0  0
 0  0      0 16032120   4792  38344    0    0     0     8  458 1341  0  0 100  0  0
 0  0      0 16032152   4792  38344    0    0     0     0  394 1303  0  0 100  0  0
ubuntu@mongos-01:/$
ubuntu@mongos-01:/$ uname -a
Linux mongos-01 3.13.0-92-generic #139-Ubuntu SMP Tue Jun 28 20:42:26 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux
ubuntu@mongos-01:/$ uname -r
3.13.0-92-generic
ubuntu@mongos-01:/$ file /sbin/init
/sbin/init: ELF 64-bit LSB  shared object, x86-64, version 1 (SYSV), dynamically linked (uses shared libs), for GNU/Linux 2.6.24, BuildID[sha1]=7a4c688d009fc1f06ffc692f5f42ab09e68582b2, stripped
ubuntu@mongos-01:/$ ls -lF / | grep lib64
drwxr-xr-x   2 root root  4096 May 26 18:03 lib64/
ubuntu@mongos-01:/$
ubuntu@mongos-01:/$ lsb_release -a
No LSB modules are available.
Distributor ID:    Ubuntu
Description:    Ubuntu 14.04.4 LTS
Release:    14.04
Codename:    trusty
ubuntu@mongos-01:/$
ubuntu@mongos-01:/$ lsmod
Module                  Size  Used by
dm_crypt               23177  0
kvm_intel             143187  0
kvm                   455843  1 kvm_intel
serio_raw              13462  0
crct10dif_pclmul       14289  0
crc32_pclmul           13113  0
aesni_intel            55624  0
aes_x86_64             17131  1 aesni_intel
lrw                    13286  1 aesni_intel
gf128mul               14951  1 lrw
glue_helper            13990  1 aesni_intel
ablk_helper            13597  1 aesni_intel
cryptd                 20359  2 aesni_intel,ablk_helper
psmouse               106692  0
floppy                 69418  0
ubuntu@mongos-01:/$
ubuntu@mongos-01:/$ lspci
00:00.0 Host bridge: Intel Corporation 440FX - 82441FX PMC [Natoma] (rev 02)
00:01.0 ISA bridge: Intel Corporation 82371SB PIIX3 ISA [Natoma/Triton II]
00:01.1 IDE interface: Intel Corporation 82371SB PIIX3 IDE [Natoma/Triton II]
00:01.2 USB controller: Intel Corporation 82371SB PIIX3 USB [Natoma/Triton II] (rev 01)
00:01.3 Bridge: Intel Corporation 82371AB/EB/MB PIIX4 ACPI (rev 03)
00:02.0 VGA compatible controller: Cirrus Logic GD 5446
00:03.0 Ethernet controller: Red Hat, Inc Virtio network device
00:04.0 SCSI storage controller: Red Hat, Inc Virtio block device
00:05.0 SCSI storage controller: Red Hat, Inc Virtio block device
00:06.0 Unclassified device [00ff]: Red Hat, Inc Virtio memory balloon
ubuntu@mongos-01:/$




Linux杂命令
sudo service --status-all
sudo a2enmod headers