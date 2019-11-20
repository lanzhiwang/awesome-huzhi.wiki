


物理网卡信息

```bash
[root@master01 ~]# lspci | grep net
81:00.0 Ethernet controller: Intel Corporation I350 Gigabit Network Connection (rev 01)
81:00.1 Ethernet controller: Intel Corporation I350 Gigabit Network Connection (rev 01)
82:00.0 Ethernet controller: Intel Corporation 82599ES 10-Gigabit SFI/SFP+ Network Connection (rev 01)
82:00.1 Ethernet controller: Intel Corporation 82599ES 10-Gigabit SFI/SFP+ Network Connection (rev 01)
83:00.0 Ethernet controller: Intel Corporation 82599ES 10-Gigabit SFI/SFP+ Network Connection (rev 01)
83:00.1 Ethernet controller: Intel Corporation 82599ES 10-Gigabit SFI/SFP+ Network Connection (rev 01)
[root@master01 ~]#

服务器上一共有三张网卡，每张网卡有两个网口，所以一共有六个网口，分别是：
ifcfg-ens4f0
ifcfg-ens4f1

ifcfg-ens7f0
ifcfg-ens7f1

ifcfg-ens8f0
ifcfg-ens8f1


[root@master01 network-scripts]# cat /etc/sysconfig/network-scripts/ifcfg-bond0
TYPE=Ethernet
BOOTPROTO=none
DEVICE=bond0
ONBOOT=yes
IPADDR=12.100.1.1
NETMASK=255.255.255.0
GATEWAY=12.100.1.254
DNS1=114.114.114.114
BONDING_OPTS="miimon=100 mode=0"
[root@master01 network-scripts]#

[root@master01 network-scripts]# cat /etc/sysconfig/network-scripts/ifcfg-bond0-storage
TYPE=Ethernet
BOOTPROTO=none
DEVICE=bond0-storage
ONBOOT=yes
IPADDR=12.100.3.1
NETMASK=255.255.255.0
BONDING_OPTS="miimon=100 mode=0"
[root@master01 network-scripts]#

[root@master01 network-scripts]# cat /etc/sysconfig/network-scripts/ifcfg-ens4f0
TYPE=Ethernet
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=static
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
IPV6_ADDR_GEN_MODE=stable-privacy
NAME=ens4f0
UUID=f0b64993-e465-4e97-9f7b-afc059670038
DEVICE=ens4f0
ONBOOT=yes
IPADDR=12.100.2.1
PREFIX=24
[root@master01 network-scripts]#
[root@master01 network-scripts]# cat /etc/sysconfig/network-scripts/ifcfg-ens4f1
TYPE=Ethernet
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=dhcp
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
IPV6_ADDR_GEN_MODE=stable-privacy
NAME=ens4f1
UUID=3ccd2a8a-2259-4ba9-9daf-de0b052adaed
DEVICE=ens4f1
ONBOOT=no
[root@master01 network-scripts]#

[root@master01 network-scripts]# cat /etc/sysconfig/network-scripts/ifcfg-ens7f0
TYPE=Ethernet
BOOTPROTO=none
DEVICE=ens7f0
ONBOOT=yes
MASTER=bond0
SLAVE=yes
[root@master01 network-scripts]#
[root@master01 network-scripts]# cat /etc/sysconfig/network-scripts/ifcfg-ens7f1
TYPE=Ethernet
BOOTPROTO=none
NAME=ens7f1
DEVICE=ens7f1
ONBOOT=yes
MASTER=bond0-storage
SLAVE=yes
[root@master01 network-scripts]#


[root@master01 network-scripts]# cat /etc/sysconfig/network-scripts/ifcfg-ens8f0
TYPE=Ethernet
BOOTPROTO=none
DEVICE=ens8f0
ONBOOT=yes
MASTER=bond0
SLAVE=yes
[root@master01 network-scripts]#
[root@master01 network-scripts]# cat /etc/sysconfig/network-scripts/ifcfg-ens8f1
TYPE=Ethernet
BOOTPROTO=none
NAME=ens8f1
DEVICE=ens8f1
ONBOOT=yes
MASTER=bond0-storage
SLAVE=yes
[root@master01 network-scripts]#

ifcfg-bond0
ifcfg-bond0-storage

原来的测试机器一共有以下六个网口
ifcfg-ens4f0
ifcfg-ens4f1

ifcfg-ens7f0
ifcfg-ens7f1

ifcfg-ens8f0
ifcfg-ens8f1

其中
ifcfg-ens4f1(12.100.2.1 管理网络)

ifcfg-ens7f0 和 ifcfg-ens8f0 绑定成 ifcfg-bond0(12.100.1.1 业务网段)

ifcfg-ens7f1 和 ifcfg-ens8f1 绑定成 ifcfg-bond0-storage(12.100.3.1 存储网段)

ifcfg-ens4f0 没有使用

```


