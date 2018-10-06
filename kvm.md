qemu 用户空间
https://www.linux-kvm.org/page/Documents

kvm 内核空间

Ubuntu上使用kvm
https://help.ubuntu.com/community/KVM

CentOS上使用kvm
https://wiki.centos.org/HowTos/KVM

Installing Virtualization Packages on an Existing Ubuntu Linux System
sudo apt-get install qemu-kvm libvirt-bin ubuntu-vm-builder bridge-utils


Installing Virtualization Packages on an Existing Red Hat Enterprise Linux System

Installing the Virtualization Packages with yum
yum install qemu-kvm qemu-img libvirt
yum install libvirt-python virt-manager virt-install libvirt-client

Installing Virtualization Package Groups
yum groupinstall "Virtualization Tools"
yum groupinstall "Virtualization Hypervisor"
yum groupinstall "Virtualization Platform"
yum groupinstall "Virtualization Client"
yum install qemu-img


yum install qemu-kvm qemu-img libvirt

To use virtualization on Red Hat Enterprise Linux, you require at minimum the qemu-kvm, qemu-img,
and libvirt packages. These packages provide the user-level KVM emulator模拟器, disk image manager, and
virtualization management tools on the host Red Hat Enterprise Linux system.

The libvirt package provides the server and host-side libraries for interacting with hypervisors and
host systems, and the libvirtd daemon that handles the library calls, manages virtual machines
and controls the hypervisor.

yum install libvirt-python virt-manager virt-install libvirt-client

libvirt-python
The libvirt-python package contains a module that permits允许 applications written in the Python
programming language to use the interface supplied by the libvirt API.

virt-manager
virt-manager, also known as Virtual Machine Manager, provides a graphical tool for
administering virtual machines. It uses the libvirt-client library as the management API.

virt-install
This package provides the virt-install command for creating virtual machines from the
command line.

libvirt-client
The libvirt-client package provides the client-side APIs and libraries for accessing libvirt
servers. The libvirt-client package includes the virsh command-line tool to manage and
control virtual machines and hypervisors from the command line or a special virtualization
shell.


kvm模拟器
[root@9l-es-postback-antiy ~]# rpm -ql qemu-kvm
/etc/ksmtuned.conf
/etc/modprobe.d/blacklist-kvm.conf
/etc/rc.d/init.d/ksm
/etc/rc.d/init.d/ksmtuned
/etc/sasl2/qemu-kvm.conf
/etc/sysconfig/ksm
/etc/sysconfig/modules/kvm.modules
/etc/udev/rules.d/80-kvm.rules
/usr/libexec/qemu-kvm
/usr/sbin/ksmtuned
/usr/share/doc/qemu-kvm-0.12.1.2/COPYING
/usr/share/doc/qemu-kvm-0.12.1.2/COPYING.LIB
/usr/share/doc/qemu-kvm-0.12.1.2/Changelog
/usr/share/doc/qemu-kvm-0.12.1.2/LICENSE
/usr/share/doc/qemu-kvm-0.12.1.2/README
/usr/share/doc/qemu-kvm-0.12.1.2/TODO
/usr/share/doc/qemu-kvm-0.12.1.2/qemu-doc.html
/usr/share/doc/qemu-kvm-0.12.1.2/qemu-tech.html
/usr/share/man/man1/qemu-kvm.1.gz
/usr/share/qemu-kvm
/usr/share/qemu-kvm/bios.bin
/usr/share/qemu-kvm/dump-guest-memory.py
/usr/share/qemu-kvm/dump-guest-memory.pyc
/usr/share/qemu-kvm/dump-guest-memory.pyo
/usr/share/qemu-kvm/extboot.bin
/usr/share/qemu-kvm/keymaps
/usr/share/qemu-kvm/keymaps/ar
/usr/share/qemu-kvm/keymaps/common
/usr/share/qemu-kvm/keymaps/da
/usr/share/qemu-kvm/keymaps/de
/usr/share/qemu-kvm/keymaps/de-ch
/usr/share/qemu-kvm/keymaps/en-gb
/usr/share/qemu-kvm/keymaps/en-us
/usr/share/qemu-kvm/keymaps/es
/usr/share/qemu-kvm/keymaps/et
/usr/share/qemu-kvm/keymaps/fi
/usr/share/qemu-kvm/keymaps/fo
/usr/share/qemu-kvm/keymaps/fr
/usr/share/qemu-kvm/keymaps/fr-be
/usr/share/qemu-kvm/keymaps/fr-ca
/usr/share/qemu-kvm/keymaps/fr-ch
/usr/share/qemu-kvm/keymaps/hr
/usr/share/qemu-kvm/keymaps/hu
/usr/share/qemu-kvm/keymaps/is
/usr/share/qemu-kvm/keymaps/it
/usr/share/qemu-kvm/keymaps/ja
/usr/share/qemu-kvm/keymaps/lt
/usr/share/qemu-kvm/keymaps/lv
/usr/share/qemu-kvm/keymaps/mk
/usr/share/qemu-kvm/keymaps/modifiers
/usr/share/qemu-kvm/keymaps/nl
/usr/share/qemu-kvm/keymaps/nl-be
/usr/share/qemu-kvm/keymaps/no
/usr/share/qemu-kvm/keymaps/pl
/usr/share/qemu-kvm/keymaps/pt
/usr/share/qemu-kvm/keymaps/pt-br
/usr/share/qemu-kvm/keymaps/ru
/usr/share/qemu-kvm/keymaps/sl
/usr/share/qemu-kvm/keymaps/sv
/usr/share/qemu-kvm/keymaps/th
/usr/share/qemu-kvm/keymaps/tr
/usr/share/qemu-kvm/linuxboot.bin
/usr/share/qemu-kvm/multiboot.bin
/usr/share/qemu-kvm/pxe-e1000.bin
/usr/share/qemu-kvm/pxe-ne2k_pci.bin
/usr/share/qemu-kvm/pxe-pcnet.bin
/usr/share/qemu-kvm/pxe-rtl8139.bin
/usr/share/qemu-kvm/pxe-virtio.bin
/usr/share/qemu-kvm/sgabios.bin
/usr/share/qemu-kvm/simpletrace.py
/usr/share/qemu-kvm/simpletrace.pyc
/usr/share/qemu-kvm/simpletrace.pyo
/usr/share/qemu-kvm/systemtap/conf.d/qemu_kvm.conf
/usr/share/qemu-kvm/systemtap/script.d/qemu_kvm.stp
/usr/share/qemu-kvm/trace-events
/usr/share/qemu-kvm/vapic.bin
/usr/share/qemu-kvm/vgabios-cirrus.bin
/usr/share/qemu-kvm/vgabios-qxl.bin
/usr/share/qemu-kvm/vgabios-stdvga.bin
/usr/share/qemu-kvm/vgabios-vmware.bin
/usr/share/qemu-kvm/vgabios.bin
/usr/share/systemtap/tapset/qemu-kvm-simpletrace.stp
/usr/share/systemtap/tapset/qemu-kvm.stp
[root@9l-es-postback-antiy ~]#

kvm磁盘管理
[root@9l-es-postback-antiy ~]# rpm -ql qemu-img
/usr/bin/qemu-img
/usr/bin/qemu-io
/usr/share/man/man1/qemu-img.1.gz
[root@9l-es-postback-antiy ~]#

kvm常驻进程
[root@9l-es-postback-antiy ~]# rpm -ql libvirt
/etc/libvirt
/etc/libvirt/libvirtd.conf
/etc/libvirt/lxc.conf
/etc/libvirt/nwfilter
/etc/libvirt/nwfilter/allow-arp.xml
/etc/libvirt/nwfilter/allow-dhcp-server.xml
/etc/libvirt/nwfilter/allow-dhcp.xml
/etc/libvirt/nwfilter/allow-incoming-ipv4.xml
/etc/libvirt/nwfilter/allow-ipv4.xml
/etc/libvirt/nwfilter/clean-traffic.xml
/etc/libvirt/nwfilter/no-arp-ip-spoofing.xml
/etc/libvirt/nwfilter/no-arp-mac-spoofing.xml
/etc/libvirt/nwfilter/no-arp-spoofing.xml
/etc/libvirt/nwfilter/no-ip-multicast.xml
/etc/libvirt/nwfilter/no-ip-spoofing.xml
/etc/libvirt/nwfilter/no-mac-broadcast.xml
/etc/libvirt/nwfilter/no-mac-spoofing.xml
/etc/libvirt/nwfilter/no-other-l2-traffic.xml
/etc/libvirt/nwfilter/no-other-rarp-traffic.xml
/etc/libvirt/nwfilter/qemu-announce-self-rarp.xml
/etc/libvirt/nwfilter/qemu-announce-self.xml
/etc/libvirt/qemu (kvm虚拟机的xml文件存放地址)
/etc/libvirt/qemu.conf
/etc/libvirt/qemu/networks
/etc/libvirt/qemu/networks/autostart
/etc/logrotate.d/libvirtd
/etc/logrotate.d/libvirtd.lxc
/etc/logrotate.d/libvirtd.qemu
/etc/rc.d/init.d/libvirtd (kvm虚拟机常驻进程)
/etc/sysconfig/libvirtd
/etc/sysctl.d/libvirtd
/usr/libexec/libvirt_iohelper
/usr/libexec/libvirt_lxc
/usr/libexec/libvirt_parthelper
/usr/sbin/libvirtd
/usr/share/augeas/lenses/libvirtd.aug
/usr/share/augeas/lenses/libvirtd_lxc.aug
/usr/share/augeas/lenses/libvirtd_qemu.aug
/usr/share/augeas/lenses/tests/test_libvirtd.aug
/usr/share/augeas/lenses/tests/test_libvirtd_lxc.aug
/usr/share/augeas/lenses/tests/test_libvirtd_qemu.aug
/usr/share/doc/libvirt-0.10.2
/usr/share/doc/libvirt-0.10.2/AUTHORS
/usr/share/doc/libvirt-0.10.2/COPYING.LIB
/usr/share/doc/libvirt-0.10.2/ChangeLog.gz
/usr/share/doc/libvirt-0.10.2/NEWS
/usr/share/doc/libvirt-0.10.2/README
/usr/share/doc/libvirt-0.10.2/TODO
/usr/share/doc/libvirt-0.10.2/libvirt-api.xml
/usr/share/doc/libvirt-0.10.2/libvirt-qemu-api.xml
/usr/share/doc/libvirt-0.10.2/libvirt-qemu-refs.xml
/usr/share/doc/libvirt-0.10.2/libvirt-refs.xml
/usr/share/doc/libvirt-0.10.2/libvirtd.upstart
/usr/share/libvirt
/usr/share/libvirt/networks
/usr/share/libvirt/networks/default.xml
/usr/share/man/man8/libvirtd.8.gz
/usr/share/polkit-1/actions/org.libvirt.unix.policy
/usr/share/systemtap/tapset/libvirt_functions.stp
/usr/share/systemtap/tapset/libvirt_probes.stp
/usr/share/systemtap/tapset/libvirt_qemu_probes.stp
/var/cache/libvirt
/var/cache/libvirt/qemu
/var/lib/libvirt/boot
/var/lib/libvirt/dnsmasq
/var/lib/libvirt/filesystems
/var/lib/libvirt/images
/var/lib/libvirt/lxc
/var/lib/libvirt/network
/var/lib/libvirt/qemu
/var/log/libvirt
/var/log/libvirt/lxc
/var/log/libvirt/qemu
/var/log/libvirt/uml
/var/run/libvirt
/var/run/libvirt/lxc
/var/run/libvirt/network
/var/run/libvirt/qemu
[root@9l-es-postback-antiy ~]#

kvm命令行管理虚拟机
[root@9l-es-postback-antiy ~]# rpm -ql libvirt-client
/etc/libvirt/libvirt.conf
/etc/rc.d/init.d/libvirt-guests
/etc/sasl2/libvirt.conf
/etc/sysconfig/libvirt-guests
/usr/bin/virsh
/usr/bin/virt-host-validate
/usr/bin/virt-pki-validate
/usr/bin/virt-xml-validate
/usr/lib64/libvirt-qemu.so.0
/usr/lib64/libvirt-qemu.so.0.10.2
/usr/lib64/libvirt.so.0
/usr/lib64/libvirt.so.0.10.2
/usr/share/doc/libvirt-client-0.10.2
/usr/share/doc/libvirt-client-0.10.2/AUTHORS
/usr/share/doc/libvirt-client-0.10.2/COPYING.LIB
/usr/share/doc/libvirt-client-0.10.2/ChangeLog.gz
/usr/share/doc/libvirt-client-0.10.2/NEWS
/usr/share/doc/libvirt-client-0.10.2/README
/usr/share/doc/libvirt-client-0.10.2/TODO
/usr/share/libvirt
/usr/share/libvirt/cpu_map.xml
/usr/share/libvirt/schemas
/usr/share/libvirt/schemas/basictypes.rng
/usr/share/libvirt/schemas/capability.rng
/usr/share/libvirt/schemas/domain.rng
/usr/share/libvirt/schemas/domaincommon.rng
/usr/share/libvirt/schemas/domainsnapshot.rng
/usr/share/libvirt/schemas/interface.rng
/usr/share/libvirt/schemas/network.rng
/usr/share/libvirt/schemas/networkcommon.rng
/usr/share/libvirt/schemas/nodedev.rng
/usr/share/libvirt/schemas/nwfilter.rng
/usr/share/libvirt/schemas/secret.rng
/usr/share/libvirt/schemas/storageencryption.rng
/usr/share/libvirt/schemas/storagepool.rng
/usr/share/libvirt/schemas/storagevol.rng
/usr/share/locale/af/LC_MESSAGES/libvirt.mo
/usr/share/locale/am/LC_MESSAGES/libvirt.mo
/usr/share/locale/ar/LC_MESSAGES/libvirt.mo
/usr/share/locale/as/LC_MESSAGES/libvirt.mo
/usr/share/locale/be/LC_MESSAGES/libvirt.mo
/usr/share/locale/bg/LC_MESSAGES/libvirt.mo
/usr/share/locale/bn/LC_MESSAGES/libvirt.mo
/usr/share/locale/bn_IN/LC_MESSAGES/libvirt.mo
/usr/share/locale/bs/LC_MESSAGES/libvirt.mo
/usr/share/locale/ca/LC_MESSAGES/libvirt.mo
/usr/share/locale/cs/LC_MESSAGES/libvirt.mo
/usr/share/locale/cy/LC_MESSAGES/libvirt.mo
/usr/share/locale/da/LC_MESSAGES/libvirt.mo
/usr/share/locale/de/LC_MESSAGES/libvirt.mo
/usr/share/locale/el/LC_MESSAGES/libvirt.mo
/usr/share/locale/en_GB/LC_MESSAGES/libvirt.mo
/usr/share/locale/es/LC_MESSAGES/libvirt.mo
/usr/share/locale/et/LC_MESSAGES/libvirt.mo
/usr/share/locale/eu_ES/LC_MESSAGES/libvirt.mo
/usr/share/locale/fa/LC_MESSAGES/libvirt.mo
/usr/share/locale/fi/LC_MESSAGES/libvirt.mo
/usr/share/locale/fr/LC_MESSAGES/libvirt.mo
/usr/share/locale/gl/LC_MESSAGES/libvirt.mo
/usr/share/locale/gu/LC_MESSAGES/libvirt.mo
/usr/share/locale/he/LC_MESSAGES/libvirt.mo
/usr/share/locale/hi/LC_MESSAGES/libvirt.mo
/usr/share/locale/hr/LC_MESSAGES/libvirt.mo
/usr/share/locale/hu/LC_MESSAGES/libvirt.mo
/usr/share/locale/hy/LC_MESSAGES/libvirt.mo
/usr/share/locale/id/LC_MESSAGES/libvirt.mo
/usr/share/locale/is/LC_MESSAGES/libvirt.mo
/usr/share/locale/it/LC_MESSAGES/libvirt.mo
/usr/share/locale/ja/LC_MESSAGES/libvirt.mo
/usr/share/locale/ka/LC_MESSAGES/libvirt.mo
/usr/share/locale/kn/LC_MESSAGES/libvirt.mo
/usr/share/locale/ko/LC_MESSAGES/libvirt.mo
/usr/share/locale/ku/LC_MESSAGES/libvirt.mo
/usr/share/locale/lo/LC_MESSAGES/libvirt.mo
/usr/share/locale/lt/LC_MESSAGES/libvirt.mo
/usr/share/locale/lv/LC_MESSAGES/libvirt.mo
/usr/share/locale/mk/LC_MESSAGES/libvirt.mo
/usr/share/locale/ml/LC_MESSAGES/libvirt.mo
/usr/share/locale/mr/LC_MESSAGES/libvirt.mo
/usr/share/locale/ms/LC_MESSAGES/libvirt.mo
/usr/share/locale/my/LC_MESSAGES/libvirt.mo
/usr/share/locale/nb/LC_MESSAGES/libvirt.mo
/usr/share/locale/nl/LC_MESSAGES/libvirt.mo
/usr/share/locale/nn/LC_MESSAGES/libvirt.mo
/usr/share/locale/nso/LC_MESSAGES/libvirt.mo
/usr/share/locale/or/LC_MESSAGES/libvirt.mo
/usr/share/locale/pa/LC_MESSAGES/libvirt.mo
/usr/share/locale/pl/LC_MESSAGES/libvirt.mo
/usr/share/locale/pt/LC_MESSAGES/libvirt.mo
/usr/share/locale/pt_BR/LC_MESSAGES/libvirt.mo
/usr/share/locale/ro/LC_MESSAGES/libvirt.mo
/usr/share/locale/ru/LC_MESSAGES/libvirt.mo
/usr/share/locale/si/LC_MESSAGES/libvirt.mo
/usr/share/locale/sk/LC_MESSAGES/libvirt.mo
/usr/share/locale/sl/LC_MESSAGES/libvirt.mo
/usr/share/locale/sq/LC_MESSAGES/libvirt.mo
/usr/share/locale/sr/LC_MESSAGES/libvirt.mo
/usr/share/locale/sr@latin/LC_MESSAGES/libvirt.mo
/usr/share/locale/sv/LC_MESSAGES/libvirt.mo
/usr/share/locale/ta/LC_MESSAGES/libvirt.mo
/usr/share/locale/te/LC_MESSAGES/libvirt.mo
/usr/share/locale/th/LC_MESSAGES/libvirt.mo
/usr/share/locale/tr/LC_MESSAGES/libvirt.mo
/usr/share/locale/uk/LC_MESSAGES/libvirt.mo
/usr/share/locale/ur/LC_MESSAGES/libvirt.mo
/usr/share/locale/vi/LC_MESSAGES/libvirt.mo
/usr/share/locale/vi_VN/LC_MESSAGES/libvirt.mo
/usr/share/locale/zh_CN/LC_MESSAGES/libvirt.mo
/usr/share/locale/zh_TW/LC_MESSAGES/libvirt.mo
/usr/share/locale/zu/LC_MESSAGES/libvirt.mo
/usr/share/man/man1/virsh.1.gz
/usr/share/man/man1/virt-host-validate.1.gz
/usr/share/man/man1/virt-pki-validate.1.gz
/usr/share/man/man1/virt-xml-validate.1.gz
/var/lib/libvirt
[root@9l-es-postback-antiy ~]#

kvm命令行安装虚拟机
[root@download3 ~]# rpm -ql virt-install
package virt-install is not installed
[root@download3 ~]# rpm -ql python-virtinst-0.600.0-31.el6.noarch ( 替换virt-install )
/usr/bin/virt-clone
/usr/bin/virt-convert
/usr/bin/virt-image
/usr/bin/virt-install
/usr/lib/python2.6/site-packages/virtconv
/usr/lib/python2.6/site-packages/virtconv/__init__.py
/usr/lib/python2.6/site-packages/virtconv/__init__.pyc
/usr/lib/python2.6/site-packages/virtconv/__init__.pyo
/usr/lib/python2.6/site-packages/virtconv/_config.py
/usr/lib/python2.6/site-packages/virtconv/_config.pyc
/usr/lib/python2.6/site-packages/virtconv/_config.pyo
/usr/lib/python2.6/site-packages/virtconv/diskcfg.py
/usr/lib/python2.6/site-packages/virtconv/diskcfg.pyc
/usr/lib/python2.6/site-packages/virtconv/diskcfg.pyo
/usr/lib/python2.6/site-packages/virtconv/formats.py
/usr/lib/python2.6/site-packages/virtconv/formats.pyc
/usr/lib/python2.6/site-packages/virtconv/formats.pyo
/usr/lib/python2.6/site-packages/virtconv/netdevcfg.py
/usr/lib/python2.6/site-packages/virtconv/netdevcfg.pyc
/usr/lib/python2.6/site-packages/virtconv/netdevcfg.pyo
/usr/lib/python2.6/site-packages/virtconv/parsers
/usr/lib/python2.6/site-packages/virtconv/parsers/__init__.py
/usr/lib/python2.6/site-packages/virtconv/parsers/__init__.pyc
/usr/lib/python2.6/site-packages/virtconv/parsers/__init__.pyo
/usr/lib/python2.6/site-packages/virtconv/parsers/ovf.py
/usr/lib/python2.6/site-packages/virtconv/parsers/ovf.pyc
/usr/lib/python2.6/site-packages/virtconv/parsers/ovf.pyo
/usr/lib/python2.6/site-packages/virtconv/parsers/virtimage.py
/usr/lib/python2.6/site-packages/virtconv/parsers/virtimage.pyc
/usr/lib/python2.6/site-packages/virtconv/parsers/virtimage.pyo
/usr/lib/python2.6/site-packages/virtconv/parsers/vmx.py
/usr/lib/python2.6/site-packages/virtconv/parsers/vmx.pyc
/usr/lib/python2.6/site-packages/virtconv/parsers/vmx.pyo
/usr/lib/python2.6/site-packages/virtconv/vmcfg.py
/usr/lib/python2.6/site-packages/virtconv/vmcfg.pyc
/usr/lib/python2.6/site-packages/virtconv/vmcfg.pyo
/usr/lib/python2.6/site-packages/virtinst
/usr/lib/python2.6/site-packages/virtinst-0.600.0-py2.6.egg-info
/usr/lib/python2.6/site-packages/virtinst/Boot.py
/usr/lib/python2.6/site-packages/virtinst/Boot.pyc
/usr/lib/python2.6/site-packages/virtinst/Boot.pyo
/usr/lib/python2.6/site-packages/virtinst/CPU.py
/usr/lib/python2.6/site-packages/virtinst/CPU.pyc
/usr/lib/python2.6/site-packages/virtinst/CPU.pyo
/usr/lib/python2.6/site-packages/virtinst/CapabilitiesParser.py
/usr/lib/python2.6/site-packages/virtinst/CapabilitiesParser.pyc
/usr/lib/python2.6/site-packages/virtinst/CapabilitiesParser.pyo
/usr/lib/python2.6/site-packages/virtinst/Clock.py
/usr/lib/python2.6/site-packages/virtinst/Clock.pyc
/usr/lib/python2.6/site-packages/virtinst/Clock.pyo
/usr/lib/python2.6/site-packages/virtinst/CloneManager.py
/usr/lib/python2.6/site-packages/virtinst/CloneManager.pyc
/usr/lib/python2.6/site-packages/virtinst/CloneManager.pyo
/usr/lib/python2.6/site-packages/virtinst/DistroInstaller.py
/usr/lib/python2.6/site-packages/virtinst/DistroInstaller.pyc
/usr/lib/python2.6/site-packages/virtinst/DistroInstaller.pyo
/usr/lib/python2.6/site-packages/virtinst/DomainFeatures.py
/usr/lib/python2.6/site-packages/virtinst/DomainFeatures.pyc
/usr/lib/python2.6/site-packages/virtinst/DomainFeatures.pyo
/usr/lib/python2.6/site-packages/virtinst/DomainNumatune.py
/usr/lib/python2.6/site-packages/virtinst/DomainNumatune.pyc
/usr/lib/python2.6/site-packages/virtinst/DomainNumatune.pyo
/usr/lib/python2.6/site-packages/virtinst/FullVirtGuest.py
/usr/lib/python2.6/site-packages/virtinst/FullVirtGuest.pyc
/usr/lib/python2.6/site-packages/virtinst/FullVirtGuest.pyo
/usr/lib/python2.6/site-packages/virtinst/Guest.py
/usr/lib/python2.6/site-packages/virtinst/Guest.pyc
/usr/lib/python2.6/site-packages/virtinst/Guest.pyo
/usr/lib/python2.6/site-packages/virtinst/ImageFetcher.py
/usr/lib/python2.6/site-packages/virtinst/ImageFetcher.pyc
/usr/lib/python2.6/site-packages/virtinst/ImageFetcher.pyo
/usr/lib/python2.6/site-packages/virtinst/ImageInstaller.py
/usr/lib/python2.6/site-packages/virtinst/ImageInstaller.pyc
/usr/lib/python2.6/site-packages/virtinst/ImageInstaller.pyo
/usr/lib/python2.6/site-packages/virtinst/ImageParser.py
/usr/lib/python2.6/site-packages/virtinst/ImageParser.pyc
/usr/lib/python2.6/site-packages/virtinst/ImageParser.pyo
/usr/lib/python2.6/site-packages/virtinst/ImportInstaller.py
/usr/lib/python2.6/site-packages/virtinst/ImportInstaller.pyc
/usr/lib/python2.6/site-packages/virtinst/ImportInstaller.pyo
/usr/lib/python2.6/site-packages/virtinst/Installer.py
/usr/lib/python2.6/site-packages/virtinst/Installer.pyc
/usr/lib/python2.6/site-packages/virtinst/Installer.pyo
/usr/lib/python2.6/site-packages/virtinst/Interface.py
/usr/lib/python2.6/site-packages/virtinst/Interface.pyc
/usr/lib/python2.6/site-packages/virtinst/Interface.pyo
/usr/lib/python2.6/site-packages/virtinst/LiveCDInstaller.py
/usr/lib/python2.6/site-packages/virtinst/LiveCDInstaller.pyc
/usr/lib/python2.6/site-packages/virtinst/LiveCDInstaller.pyo
/usr/lib/python2.6/site-packages/virtinst/NodeDeviceParser.py
/usr/lib/python2.6/site-packages/virtinst/NodeDeviceParser.pyc
/usr/lib/python2.6/site-packages/virtinst/NodeDeviceParser.pyo
/usr/lib/python2.6/site-packages/virtinst/OSDistro.py
/usr/lib/python2.6/site-packages/virtinst/OSDistro.pyc
/usr/lib/python2.6/site-packages/virtinst/OSDistro.pyo
/usr/lib/python2.6/site-packages/virtinst/PXEInstaller.py
/usr/lib/python2.6/site-packages/virtinst/PXEInstaller.pyc
/usr/lib/python2.6/site-packages/virtinst/PXEInstaller.pyo
/usr/lib/python2.6/site-packages/virtinst/ParaVirtGuest.py
/usr/lib/python2.6/site-packages/virtinst/ParaVirtGuest.pyc
/usr/lib/python2.6/site-packages/virtinst/ParaVirtGuest.pyo
/usr/lib/python2.6/site-packages/virtinst/Seclabel.py
/usr/lib/python2.6/site-packages/virtinst/Seclabel.pyc
/usr/lib/python2.6/site-packages/virtinst/Seclabel.pyo
/usr/lib/python2.6/site-packages/virtinst/Storage.py
/usr/lib/python2.6/site-packages/virtinst/Storage.pyc
/usr/lib/python2.6/site-packages/virtinst/Storage.pyo
/usr/lib/python2.6/site-packages/virtinst/User.py
/usr/lib/python2.6/site-packages/virtinst/User.pyc
/usr/lib/python2.6/site-packages/virtinst/User.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualAudio.py
/usr/lib/python2.6/site-packages/virtinst/VirtualAudio.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualAudio.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualCharDevice.py
/usr/lib/python2.6/site-packages/virtinst/VirtualCharDevice.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualCharDevice.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualController.py
/usr/lib/python2.6/site-packages/virtinst/VirtualController.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualController.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualDevice.py
/usr/lib/python2.6/site-packages/virtinst/VirtualDevice.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualDevice.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualDisk.py
/usr/lib/python2.6/site-packages/virtinst/VirtualDisk.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualDisk.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualFilesystem.py
/usr/lib/python2.6/site-packages/virtinst/VirtualFilesystem.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualFilesystem.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualGraphics.py
/usr/lib/python2.6/site-packages/virtinst/VirtualGraphics.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualGraphics.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualHostDevice.py
/usr/lib/python2.6/site-packages/virtinst/VirtualHostDevice.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualHostDevice.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualInputDevice.py
/usr/lib/python2.6/site-packages/virtinst/VirtualInputDevice.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualInputDevice.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualNetworkInterface.py
/usr/lib/python2.6/site-packages/virtinst/VirtualNetworkInterface.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualNetworkInterface.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualPanicDevice.py
/usr/lib/python2.6/site-packages/virtinst/VirtualPanicDevice.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualPanicDevice.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualRedirDevice.py
/usr/lib/python2.6/site-packages/virtinst/VirtualRedirDevice.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualRedirDevice.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualSmartCardDevice.py
/usr/lib/python2.6/site-packages/virtinst/VirtualSmartCardDevice.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualSmartCardDevice.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualVideoDevice.py
/usr/lib/python2.6/site-packages/virtinst/VirtualVideoDevice.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualVideoDevice.pyo
/usr/lib/python2.6/site-packages/virtinst/VirtualWatchdog.py
/usr/lib/python2.6/site-packages/virtinst/VirtualWatchdog.pyc
/usr/lib/python2.6/site-packages/virtinst/VirtualWatchdog.pyo
/usr/lib/python2.6/site-packages/virtinst/XMLBuilderDomain.py
/usr/lib/python2.6/site-packages/virtinst/XMLBuilderDomain.pyc
/usr/lib/python2.6/site-packages/virtinst/XMLBuilderDomain.pyo
/usr/lib/python2.6/site-packages/virtinst/__init__.py
/usr/lib/python2.6/site-packages/virtinst/__init__.pyc
/usr/lib/python2.6/site-packages/virtinst/__init__.pyo
/usr/lib/python2.6/site-packages/virtinst/_config.py
/usr/lib/python2.6/site-packages/virtinst/_config.pyc
/usr/lib/python2.6/site-packages/virtinst/_config.pyo
/usr/lib/python2.6/site-packages/virtinst/_util.py
/usr/lib/python2.6/site-packages/virtinst/_util.pyc
/usr/lib/python2.6/site-packages/virtinst/_util.pyo
/usr/lib/python2.6/site-packages/virtinst/cli.py
/usr/lib/python2.6/site-packages/virtinst/cli.pyc
/usr/lib/python2.6/site-packages/virtinst/cli.pyo
/usr/lib/python2.6/site-packages/virtinst/keytable.py
/usr/lib/python2.6/site-packages/virtinst/keytable.pyc
/usr/lib/python2.6/site-packages/virtinst/keytable.pyo
/usr/lib/python2.6/site-packages/virtinst/osdict.py
/usr/lib/python2.6/site-packages/virtinst/osdict.pyc
/usr/lib/python2.6/site-packages/virtinst/osdict.pyo
/usr/lib/python2.6/site-packages/virtinst/support.py
/usr/lib/python2.6/site-packages/virtinst/support.pyc
/usr/lib/python2.6/site-packages/virtinst/support.pyo
/usr/lib/python2.6/site-packages/virtinst/util.py
/usr/lib/python2.6/site-packages/virtinst/util.pyc
/usr/lib/python2.6/site-packages/virtinst/util.pyo
/usr/lib/python2.6/site-packages/virtinst/version.py
/usr/lib/python2.6/site-packages/virtinst/version.pyc
/usr/lib/python2.6/site-packages/virtinst/version.pyo
/usr/sbin/virt-install
/usr/share/doc/python-virtinst-0.600.0
/usr/share/doc/python-virtinst-0.600.0/AUTHORS
/usr/share/doc/python-virtinst-0.600.0/COPYING
/usr/share/doc/python-virtinst-0.600.0/ChangeLog
/usr/share/doc/python-virtinst-0.600.0/NEWS
/usr/share/doc/python-virtinst-0.600.0/README
/usr/share/doc/python-virtinst-0.600.0/example1.xml
/usr/share/doc/python-virtinst-0.600.0/image.rng
/usr/share/locale/es/LC_MESSAGES/virtinst.mo
/usr/share/locale/fr/LC_MESSAGES/virtinst.mo
/usr/share/locale/it/LC_MESSAGES/virtinst.mo
/usr/share/locale/ja/LC_MESSAGES/virtinst.mo
/usr/share/locale/nl/LC_MESSAGES/virtinst.mo
/usr/share/locale/pl/LC_MESSAGES/virtinst.mo
/usr/share/locale/pt_BR/LC_MESSAGES/virtinst.mo
/usr/share/locale/ru/LC_MESSAGES/virtinst.mo
/usr/share/locale/sr/LC_MESSAGES/virtinst.mo
/usr/share/locale/sr@latin/LC_MESSAGES/virtinst.mo
/usr/share/locale/uk/LC_MESSAGES/virtinst.mo
/usr/share/locale/zh_CN/LC_MESSAGES/virtinst.mo
/usr/share/man/man1/virt-clone.1.gz
/usr/share/man/man1/virt-convert.1.gz
/usr/share/man/man1/virt-image.1.gz
/usr/share/man/man1/virt-install.1.gz
/usr/share/man/man5/virt-image.5.gz
[root@download3 ~]#

libvirt API的Python接口封装, libvirt是kvm常驻进程
[root@9l-es-postback-antiy ~]# rpm -ql libvirt-python
/usr/lib64/python2.6/site-packages/libvirt.py
/usr/lib64/python2.6/site-packages/libvirt.pyc
/usr/lib64/python2.6/site-packages/libvirt.pyo
/usr/lib64/python2.6/site-packages/libvirt_qemu.py
/usr/lib64/python2.6/site-packages/libvirt_qemu.pyc
/usr/lib64/python2.6/site-packages/libvirt_qemu.pyo
/usr/lib64/python2.6/site-packages/libvirtmod.so
/usr/lib64/python2.6/site-packages/libvirtmod_qemu.so
/usr/share/doc/libvirt-python-0.10.2
/usr/share/doc/libvirt-python-0.10.2/AUTHORS
/usr/share/doc/libvirt-python-0.10.2/COPYING.LIB
/usr/share/doc/libvirt-python-0.10.2/NEWS
/usr/share/doc/libvirt-python-0.10.2/README
/usr/share/doc/libvirt-python-0.10.2/TODO
/usr/share/doc/libvirt-python-0.10.2/basic.py
/usr/share/doc/libvirt-python-0.10.2/create.py
/usr/share/doc/libvirt-python-0.10.2/error.py
/usr/share/doc/libvirt-python-0.10.2/events-python
/usr/share/doc/libvirt-python-0.10.2/events-python/event-test.py
/usr/share/doc/libvirt-python-0.10.2/node.py
/usr/share/doc/libvirt-python-0.10.2/python
/usr/share/doc/libvirt-python-0.10.2/python/Makefile.am
/usr/share/doc/libvirt-python-0.10.2/python/README
/usr/share/doc/libvirt-python-0.10.2/python/consolecallback.py
/usr/share/doc/libvirt-python-0.10.2/python/dominfo.py
/usr/share/doc/libvirt-python-0.10.2/python/domrestore.py
/usr/share/doc/libvirt-python-0.10.2/python/domsave.py
/usr/share/doc/libvirt-python-0.10.2/python/domstart.py
/usr/share/doc/libvirt-python-0.10.2/python/esxlist.py
/usr/share/doc/libvirt-python-0.10.2/uuid.py
[root@9l-es-postback-antiy ~]#

libvirt-client接口封装，libvirt-client是kvm命令行管理虚拟机
[root@9l-es-postback-antiy ~]# rpm -ql virt-manager
/etc/gconf/schemas/virt-manager.schemas
/usr/bin/virt-manager
/usr/libexec/virt-manager-launch
/usr/share/applications/virt-manager.desktop
/usr/share/dbus-1/services/virt-manager.service
/usr/share/doc/virt-manager-0.9.0
/usr/share/doc/virt-manager-0.9.0/AUTHORS
/usr/share/doc/virt-manager-0.9.0/COPYING
/usr/share/doc/virt-manager-0.9.0/COPYING-DOCS
/usr/share/doc/virt-manager-0.9.0/ChangeLog
/usr/share/doc/virt-manager-0.9.0/NEWS
/usr/share/doc/virt-manager-0.9.0/README
/usr/share/icons/hicolor/16x16/apps/virt-manager.png
/usr/share/icons/hicolor/22x22/apps/virt-manager.png
/usr/share/icons/hicolor/24x24/apps/virt-manager.png
/usr/share/icons/hicolor/256x256/apps/virt-manager.png
/usr/share/icons/hicolor/32x32/apps/virt-manager.png
/usr/share/icons/hicolor/48x48/apps/virt-manager.png
/usr/share/locale/as/LC_MESSAGES/virt-manager.mo
/usr/share/locale/bg/LC_MESSAGES/virt-manager.mo
/usr/share/locale/bn_IN/LC_MESSAGES/virt-manager.mo
/usr/share/locale/bs/LC_MESSAGES/virt-manager.mo
/usr/share/locale/ca/LC_MESSAGES/virt-manager.mo
/usr/share/locale/cs/LC_MESSAGES/virt-manager.mo
/usr/share/locale/da/LC_MESSAGES/virt-manager.mo
/usr/share/locale/de/LC_MESSAGES/virt-manager.mo
/usr/share/locale/es/LC_MESSAGES/virt-manager.mo
/usr/share/locale/fi/LC_MESSAGES/virt-manager.mo
/usr/share/locale/fr/LC_MESSAGES/virt-manager.mo
/usr/share/locale/gu/LC_MESSAGES/virt-manager.mo
/usr/share/locale/hi/LC_MESSAGES/virt-manager.mo
/usr/share/locale/hr/LC_MESSAGES/virt-manager.mo
/usr/share/locale/hu/LC_MESSAGES/virt-manager.mo
/usr/share/locale/is/LC_MESSAGES/virt-manager.mo
/usr/share/locale/it/LC_MESSAGES/virt-manager.mo
/usr/share/locale/ja/LC_MESSAGES/virt-manager.mo
/usr/share/locale/kn/LC_MESSAGES/virt-manager.mo
/usr/share/locale/ko/LC_MESSAGES/virt-manager.mo
/usr/share/locale/ml/LC_MESSAGES/virt-manager.mo
/usr/share/locale/mr/LC_MESSAGES/virt-manager.mo
/usr/share/locale/ms/LC_MESSAGES/virt-manager.mo
/usr/share/locale/nb/LC_MESSAGES/virt-manager.mo
/usr/share/locale/nl/LC_MESSAGES/virt-manager.mo
/usr/share/locale/or/LC_MESSAGES/virt-manager.mo
/usr/share/locale/pa/LC_MESSAGES/virt-manager.mo
/usr/share/locale/pl/LC_MESSAGES/virt-manager.mo
/usr/share/locale/pt/LC_MESSAGES/virt-manager.mo
/usr/share/locale/pt_BR/LC_MESSAGES/virt-manager.mo
/usr/share/locale/ro/LC_MESSAGES/virt-manager.mo
/usr/share/locale/ru/LC_MESSAGES/virt-manager.mo
/usr/share/locale/sr/LC_MESSAGES/virt-manager.mo
/usr/share/locale/sr@latin/LC_MESSAGES/virt-manager.mo
/usr/share/locale/sv/LC_MESSAGES/virt-manager.mo
/usr/share/locale/ta/LC_MESSAGES/virt-manager.mo
/usr/share/locale/te/LC_MESSAGES/virt-manager.mo
/usr/share/locale/tr/LC_MESSAGES/virt-manager.mo
/usr/share/locale/uk/LC_MESSAGES/virt-manager.mo
/usr/share/locale/zh_CN/LC_MESSAGES/virt-manager.mo
/usr/share/locale/zh_TW/LC_MESSAGES/virt-manager.mo
/usr/share/man/man1/virt-manager.1.gz
/usr/share/virt-manager
/usr/share/virt-manager/icons
/usr/share/virt-manager/icons/hicolor
/usr/share/virt-manager/icons/hicolor/16x16
/usr/share/virt-manager/icons/hicolor/16x16/actions
/usr/share/virt-manager/icons/hicolor/16x16/actions/icon_console.png
/usr/share/virt-manager/icons/hicolor/16x16/actions/vm_new.png
/usr/share/virt-manager/icons/hicolor/22x22
/usr/share/virt-manager/icons/hicolor/22x22/actions
/usr/share/virt-manager/icons/hicolor/22x22/actions/icon_console.png
/usr/share/virt-manager/icons/hicolor/22x22/actions/icon_details.png
/usr/share/virt-manager/icons/hicolor/22x22/actions/vm_new.png
/usr/share/virt-manager/icons/hicolor/22x22/devices
/usr/share/virt-manager/icons/hicolor/22x22/devices/device_cpu.png
/usr/share/virt-manager/icons/hicolor/22x22/devices/device_mem.png
/usr/share/virt-manager/icons/hicolor/22x22/devices/device_pci.png
/usr/share/virt-manager/icons/hicolor/22x22/devices/device_serial.png
/usr/share/virt-manager/icons/hicolor/22x22/devices/device_usb.png
/usr/share/virt-manager/icons/hicolor/24x24
/usr/share/virt-manager/icons/hicolor/24x24/actions
/usr/share/virt-manager/icons/hicolor/24x24/actions/icon_console.png
/usr/share/virt-manager/icons/hicolor/24x24/actions/vm_new.png
/usr/share/virt-manager/icons/hicolor/32x32
/usr/share/virt-manager/icons/hicolor/32x32/actions
/usr/share/virt-manager/icons/hicolor/32x32/actions/icon_console.png
/usr/share/virt-manager/icons/hicolor/32x32/actions/vm_new.png
/usr/share/virt-manager/icons/hicolor/32x32/status
/usr/share/virt-manager/icons/hicolor/32x32/status/state_paused.png
/usr/share/virt-manager/icons/hicolor/32x32/status/state_running.png
/usr/share/virt-manager/icons/hicolor/32x32/status/state_shutoff.png
/usr/share/virt-manager/icons/hicolor/48x48
/usr/share/virt-manager/icons/hicolor/48x48/actions
/usr/share/virt-manager/icons/hicolor/48x48/actions/vm_clone_wizard.png
/usr/share/virt-manager/icons/hicolor/48x48/actions/vm_delete_wizard.png
/usr/share/virt-manager/icons/hicolor/48x48/actions/vm_import_wizard.png
/usr/share/virt-manager/icons/hicolor/48x48/actions/vm_new_wizard.png
/usr/share/virt-manager/virt-manager.py
/usr/share/virt-manager/virt-manager.pyc
/usr/share/virt-manager/virt-manager.pyo
/usr/share/virt-manager/virtManager
/usr/share/virt-manager/virtManager/IPy.py
/usr/share/virt-manager/virtManager/IPy.pyc
/usr/share/virt-manager/virtManager/IPy.pyo
/usr/share/virt-manager/virtManager/__init__.py
/usr/share/virt-manager/virtManager/__init__.pyc
/usr/share/virt-manager/virtManager/__init__.pyo
/usr/share/virt-manager/virtManager/about.py
/usr/share/virt-manager/virtManager/about.pyc
/usr/share/virt-manager/virtManager/about.pyo
/usr/share/virt-manager/virtManager/addhardware.py
/usr/share/virt-manager/virtManager/addhardware.pyc
/usr/share/virt-manager/virtManager/addhardware.pyo
/usr/share/virt-manager/virtManager/asyncjob.py
/usr/share/virt-manager/virtManager/asyncjob.pyc
/usr/share/virt-manager/virtManager/asyncjob.pyo
/usr/share/virt-manager/virtManager/autodrawer.py
/usr/share/virt-manager/virtManager/autodrawer.pyc
/usr/share/virt-manager/virtManager/autodrawer.pyo
/usr/share/virt-manager/virtManager/baseclass.py
/usr/share/virt-manager/virtManager/baseclass.pyc
/usr/share/virt-manager/virtManager/baseclass.pyo
/usr/share/virt-manager/virtManager/choosecd.py
/usr/share/virt-manager/virtManager/choosecd.pyc
/usr/share/virt-manager/virtManager/choosecd.pyo
/usr/share/virt-manager/virtManager/cli.py
/usr/share/virt-manager/virtManager/cli.pyc
/usr/share/virt-manager/virtManager/cli.pyo
/usr/share/virt-manager/virtManager/clone.py
/usr/share/virt-manager/virtManager/clone.pyc
/usr/share/virt-manager/virtManager/clone.pyo
/usr/share/virt-manager/virtManager/config.py
/usr/share/virt-manager/virtManager/config.pyc
/usr/share/virt-manager/virtManager/config.pyo
/usr/share/virt-manager/virtManager/connect.py
/usr/share/virt-manager/virtManager/connect.pyc
/usr/share/virt-manager/virtManager/connect.pyo
/usr/share/virt-manager/virtManager/connection.py
/usr/share/virt-manager/virtManager/connection.pyc
/usr/share/virt-manager/virtManager/connection.pyo
/usr/share/virt-manager/virtManager/console.py
/usr/share/virt-manager/virtManager/console.pyc
/usr/share/virt-manager/virtManager/console.pyo
/usr/share/virt-manager/virtManager/create.py
/usr/share/virt-manager/virtManager/create.pyc
/usr/share/virt-manager/virtManager/create.pyo
/usr/share/virt-manager/virtManager/createinterface.py
/usr/share/virt-manager/virtManager/createinterface.pyc
/usr/share/virt-manager/virtManager/createinterface.pyo
/usr/share/virt-manager/virtManager/createmeter.py
/usr/share/virt-manager/virtManager/createmeter.pyc
/usr/share/virt-manager/virtManager/createmeter.pyo
/usr/share/virt-manager/virtManager/createnet.py
/usr/share/virt-manager/virtManager/createnet.pyc
/usr/share/virt-manager/virtManager/createnet.pyo
/usr/share/virt-manager/virtManager/createpool.py
/usr/share/virt-manager/virtManager/createpool.pyc
/usr/share/virt-manager/virtManager/createpool.pyo
/usr/share/virt-manager/virtManager/createvol.py
/usr/share/virt-manager/virtManager/createvol.pyc
/usr/share/virt-manager/virtManager/createvol.pyo
/usr/share/virt-manager/virtManager/delete.py
/usr/share/virt-manager/virtManager/delete.pyc
/usr/share/virt-manager/virtManager/delete.pyo
/usr/share/virt-manager/virtManager/details.py
/usr/share/virt-manager/virtManager/details.pyc
/usr/share/virt-manager/virtManager/details.pyo
/usr/share/virt-manager/virtManager/domain.py
/usr/share/virt-manager/virtManager/domain.pyc
/usr/share/virt-manager/virtManager/domain.pyo
/usr/share/virt-manager/virtManager/engine.py
/usr/share/virt-manager/virtManager/engine.pyc
/usr/share/virt-manager/virtManager/engine.pyo
/usr/share/virt-manager/virtManager/error.py
/usr/share/virt-manager/virtManager/error.pyc
/usr/share/virt-manager/virtManager/error.pyo
/usr/share/virt-manager/virtManager/graphwidgets.py
/usr/share/virt-manager/virtManager/graphwidgets.pyc
/usr/share/virt-manager/virtManager/graphwidgets.pyo
/usr/share/virt-manager/virtManager/guidiff.py
/usr/share/virt-manager/virtManager/guidiff.pyc
/usr/share/virt-manager/virtManager/guidiff.pyo
/usr/share/virt-manager/virtManager/halhelper.py
/usr/share/virt-manager/virtManager/halhelper.pyc
/usr/share/virt-manager/virtManager/halhelper.pyo
/usr/share/virt-manager/virtManager/host.py
/usr/share/virt-manager/virtManager/host.pyc
/usr/share/virt-manager/virtManager/host.pyo
/usr/share/virt-manager/virtManager/inspection.py
/usr/share/virt-manager/virtManager/inspection.pyc
/usr/share/virt-manager/virtManager/inspection.pyo
/usr/share/virt-manager/virtManager/inspectiondata.py
/usr/share/virt-manager/virtManager/inspectiondata.pyc
/usr/share/virt-manager/virtManager/inspectiondata.pyo
/usr/share/virt-manager/virtManager/interface.py
/usr/share/virt-manager/virtManager/interface.pyc
/usr/share/virt-manager/virtManager/interface.pyo
/usr/share/virt-manager/virtManager/keyring.py
/usr/share/virt-manager/virtManager/keyring.pyc
/usr/share/virt-manager/virtManager/keyring.pyo
/usr/share/virt-manager/virtManager/libvirtglib.py
/usr/share/virt-manager/virtManager/libvirtglib.pyc
/usr/share/virt-manager/virtManager/libvirtglib.pyo
/usr/share/virt-manager/virtManager/libvirtobject.py
/usr/share/virt-manager/virtManager/libvirtobject.pyc
/usr/share/virt-manager/virtManager/libvirtobject.pyo
/usr/share/virt-manager/virtManager/manager.py
/usr/share/virt-manager/virtManager/manager.pyc
/usr/share/virt-manager/virtManager/manager.pyo
/usr/share/virt-manager/virtManager/mediadev.py
/usr/share/virt-manager/virtManager/mediadev.pyc
/usr/share/virt-manager/virtManager/mediadev.pyo
/usr/share/virt-manager/virtManager/migrate.py
/usr/share/virt-manager/virtManager/migrate.pyc
/usr/share/virt-manager/virtManager/migrate.pyo
/usr/share/virt-manager/virtManager/netdev.py
/usr/share/virt-manager/virtManager/netdev.pyc
/usr/share/virt-manager/virtManager/netdev.pyo
/usr/share/virt-manager/virtManager/network.py
/usr/share/virt-manager/virtManager/network.pyc
/usr/share/virt-manager/virtManager/network.pyo
/usr/share/virt-manager/virtManager/nodedev.py
/usr/share/virt-manager/virtManager/nodedev.pyc
/usr/share/virt-manager/virtManager/nodedev.pyo
/usr/share/virt-manager/virtManager/preferences.py
/usr/share/virt-manager/virtManager/preferences.pyc
/usr/share/virt-manager/virtManager/preferences.pyo
/usr/share/virt-manager/virtManager/remote.py
/usr/share/virt-manager/virtManager/remote.pyc
/usr/share/virt-manager/virtManager/remote.pyo
/usr/share/virt-manager/virtManager/secret.py
/usr/share/virt-manager/virtManager/secret.pyc
/usr/share/virt-manager/virtManager/secret.pyo
/usr/share/virt-manager/virtManager/serialcon.py
/usr/share/virt-manager/virtManager/serialcon.pyc
/usr/share/virt-manager/virtManager/serialcon.pyo
/usr/share/virt-manager/virtManager/storagebrowse.py
/usr/share/virt-manager/virtManager/storagebrowse.pyc
/usr/share/virt-manager/virtManager/storagebrowse.pyo
/usr/share/virt-manager/virtManager/storagepool.py
/usr/share/virt-manager/virtManager/storagepool.pyc
/usr/share/virt-manager/virtManager/storagepool.pyo
/usr/share/virt-manager/virtManager/storagevol.py
/usr/share/virt-manager/virtManager/storagevol.pyc
/usr/share/virt-manager/virtManager/storagevol.pyo
/usr/share/virt-manager/virtManager/systray.py
/usr/share/virt-manager/virtManager/systray.pyc
/usr/share/virt-manager/virtManager/systray.pyo
/usr/share/virt-manager/virtManager/uihelpers.py
/usr/share/virt-manager/virtManager/uihelpers.pyc
/usr/share/virt-manager/virtManager/uihelpers.pyo
/usr/share/virt-manager/virtManager/util.py
/usr/share/virt-manager/virtManager/util.pyc
/usr/share/virt-manager/virtManager/util.pyo
/usr/share/virt-manager/vmm-about.glade
/usr/share/virt-manager/vmm-add-hardware.glade
/usr/share/virt-manager/vmm-choose-cd.glade
/usr/share/virt-manager/vmm-clone.glade
/usr/share/virt-manager/vmm-create-interface.glade
/usr/share/virt-manager/vmm-create-net.glade
/usr/share/virt-manager/vmm-create-pool.glade
/usr/share/virt-manager/vmm-create-vol.glade
/usr/share/virt-manager/vmm-create.glade
/usr/share/virt-manager/vmm-delete.glade
/usr/share/virt-manager/vmm-details.glade
/usr/share/virt-manager/vmm-host.glade
/usr/share/virt-manager/vmm-manager.glade
/usr/share/virt-manager/vmm-migrate.glade
/usr/share/virt-manager/vmm-open-connection.glade
/usr/share/virt-manager/vmm-preferences.glade
/usr/share/virt-manager/vmm-progress.glade
/usr/share/virt-manager/vmm-storage-browse.glade
[root@9l-es-postback-antiy ~]#


qemu-img
/usr/bin/qemu-img
/usr/bin/qemu-io

libvirt-client
/usr/bin/virsh
/usr/bin/virt-host-validate
/usr/bin/virt-pki-validate
/usr/bin/virt-xml-validate

virt-install(python-virtinst-0.600.0-31.el6.noarch)
/usr/bin/virt-clone
/usr/bin/virt-convert
/usr/bin/virt-image
/usr/bin/virt-install

virt-manager
/usr/bin/virt-manager



kvm虚拟机的命令行管理方式

1、虚拟机磁盘的创建
创建一个全新的kvm虚拟机，第一步应该是创建需要使用的虚拟机磁盘，qemu-img命令用于创建虚拟机磁盘：
a. 创建一个空间为40G的虚拟机磁盘文件disk.img，镜像格式为qcow2:
    qemu-img create -f qcow2 ./disk.img 40G
    注意，由于是松散文件，此时创建后的磁盘文件体积暂时还很小。
b.基于已有的虚拟磁盘文件base.img来创建虚拟磁盘disk.img，相当于“克隆”的功能：
   qemu-img create -b base.img -f qcow2 ./disk.img 40G
   注意，此处使用-b参数来指定已有的磁盘文件，使用该方式生成的虚拟机磁盘文件虽然体积小，但已具有磁盘文件base.img的全部功能，且此时disk.img文件仅会存储与基础镜像的差异，是大规模部署相同业务时的首选方案。但在进行虚拟机迁移的时候，千万不要忘记将base.img文件也一并移走。

2、编写虚拟机配置文件origin.xml
kvm虚拟机可以使用命令行的方式启动，但是需要带着众多参数，记忆麻烦，管理也困难，因此libvirtd这个服务在管理kvm虚拟机时，使用了xml文件来存储虚拟机的参数配置，一个标准的kvm虚拟机配置文件如下：


<domain type='kvm'>
    <!--此处标志着虚拟机的名称，该名称不能与当前系统中已有的虚拟机名称冲突-->
    <name>origin</name>

    <!--
    此处配置虚拟机的内存，分为两个参数，memory元素指定了虚拟机启动时占用的最大内存，
    currentMemory元素指定了虚拟机系统正常运行时占用的内存，参数unit指定了单位。
    两个参数可以设置为同一个值
    -->
    <memory unit='KiB'>4194304</memory>
    <currentMemory unit='KiB'>4194304</currentMemory>

    <vcpu placement='static'>1</vcpu>

    <os>
        <!--type指虚拟机的类型，hvm表示全虚拟化，一般不需要修改此处-->
        <type arch='x86_64'>hvm</type>

        <!--
        boot元素指定了启动虚拟机的设备及设备的启动顺序，示例中的配置指定了两个可用于启动的设备：cdrom和磁盘，
        由于需要全新安装一个操作系统，所以将cdrom放到了hd的前面，可以让虚拟机启动后先从光驱启动
        -->
        <boot dev='cdrom'/>
        <boot dev='hd'/>

    </os>

    <features>
        <acpi/>
        <apic/>
        <pae/>
    </features>

    <clock offset='localtime'/>

    <on_poweroff>destroy</on_poweroff>

    <on_reboot>restart</on_reboot>

    <on_crash>restart</on_crash>

    <devices>
        <!--
        此处指定了启动虚拟机使用的模拟器位置，确认此处配置的路径与系统中的qemu-kvm路径一致即可，
        在redhat系列的操作系统中使用yum来安装kvm的话，该选项一般不需要修改
        -->
        <emulator>/usr/libexec/qemu-kvm</emulator>

        <!--
        此处配置虚拟机使用的硬盘，需要注意已创建的虚拟机磁盘的格式与type参数指定的类型一致，
        source元素的file参数指定的路径即为已创建的虚拟机磁盘的路径。
        该配置项中的cache参数可修改为none、writethrough和writeback，三种参数各有利弊，
        但对于虚拟机中仅做少量文件写入的计算型业务来说，推荐使用writeback的模式，可以在少量数据写入时利用缓存达到较高的速度。
        该配置中的target元素指定了使用virtio驱动，可以提高虚拟机磁盘的性能，
        但是需要注意的是，非server版的windows系统对该驱动并非原生支持，
        当要创建全新的windows虚拟机时，可以先去掉该选项，或是再创建一个floppy设备来放置virtio驱动。
        -->
        <disk type='file' device='disk'>
            <driver name='qemu' type='qcow2' cache='writeback'/>
            <source file='/opt/dyn_vm/vmdk/origin.img'/>
            <target dev='vda' bus='virtio'/>
        </disk>

        <!--此处是对cdrom设备的配置，仅需要修改光盘镜像的路径即可-->
        <disk type='file' device='cdrom'>
            <driver name='qemu' type='raw'/>
            <source file='/opt/dyn_vm/iso/ubuntu-10.04.4-alternate-amd64.iso'/>
            <target dev='hdc' bus='ide'/>
            <readonly/>
        </disk>

        <!--该配置指定了虚拟机的网卡信息，
        libvirt默认提供了一个名为default的虚拟网络，创建的虚拟机使用该网络以NAT方式连接外网。
        在不使用桥接的情况下，该default虚拟网络可以支持使用，不必进行修改
        -->
        <interface type='network'>
            <source network='default'/>
            <model type='virtio'/>
        </interface>

        <input type='tablet' bus='usb'/>

        <input type='mouse' bus='ps2'/>

        <!--
        该配置为虚拟机使用的图形设备的信息，此处选择使用vnc作为外部连接虚拟机的图形方式，端口为5955，
        autoport参数可配置是否每次启动虚拟机时自动生成一个端口，listen参数指定了只能由哪些IP段的机器连接该vnc
        -->
        <graphics type='vnc' port='5955' autoport='no' listen='0.0.0.0'>

        </graphics>

    </devices>

</domain>

3、定义虚拟机
虚拟机的配置文件origin.xml编写完成后，可以使用以下命令来定义该虚拟机：
virsh define origin.xml

4、启动虚拟机
可以使用“start + 虚拟机名称”命令来启动已定义的虚拟机：
virsh start origin

5、查看虚拟机的vnc端口
使用vncdisplay来查看虚拟机使用vnc端口
virsh vncdisplay origin
virt-manager
WebVirtCloud
arp -an 52:50:0c:7a:20:01
grep 52:50:0c:7a:20:01 -rn /var/lib/libvirt/dnsmasq
vncviewer port-id

6、关闭虚拟机
最正常的关闭虚拟机的方式就是在虚拟机系统中执行关机命令来关闭系统，如果虚拟机系统支持acpi，还可以使用以下的命令在外部优雅地关闭该虚拟机：
virsh shutdown origin
如果虚拟机已死机，或是该虚拟机不再重要，需要删除，则可以使用以下的命令来直接对虚拟机造成“拔电源”的效果：
virsh destroy origin

7、删除虚拟机
如果需要删除虚拟机，则需要执行undefine命令来取消该虚拟机的定义：
virsh undefine origin

kvm虚拟机默认XML文件存放位置
/etc/libvirt/qemu

kvm虚拟机默认镜像文件存放位置
/var/lib/libvirt/images/




kvm虚拟机使用桥接联网的配置方法

默认情况下kvm虚拟机使用NAT方式来联网，如果希望使用桥接方式来联网，则需要按照以下的方式来进行配置：

1、配置桥接网络
已redhat系列的操作系统为例，我们需要在实体机中创建一个桥接设备，让实体机网卡及kvm虚拟机的网卡直接连接到这个桥接设备上，可以在/etc/sysconfig/network-scripts目录下创建配置文件ifcfg-br0来创建一个网桥设备br0：
vim /etc/sysconfig/network-scripts/ifcfg-br0 ，实际上该网桥设备的配置与当前实体机使用的物理网卡的配置内容相似，只是类型是网桥而已。
该配置文件内容如下：


DEVICE="br0"
ONBOOT="yes"
TYPE=Bridge
NM_CONTROLLED=no
BOOTPROTO="none"
IPADDR=192.168.12.17
NETMASK=255.255.255.0
GATEWAY=192.168.12.1

2、配置物理网卡
创建网桥设备br0之后，需要将当前实体机使用的物理网卡连接到这个网桥上，如果当前实体机使用的网卡是eth0，则此时ifcfg-eth0配置文件的内容需要修改为以下的样子：


DEVICE="eth0"
ONBOOT="yes"
TYPE=Ethernet
NM_CONTROLLED=no
BRIDGE=br0

可以看到，此时eth0的配置文件不需要指定IP，只需要指定连接至br0这个网桥即可。

3、修改虚拟机配置文件
此时在需要使用网桥来连接网络的虚拟机中配置网络如下即可：


<interface type='bridge'>
  <source bridge='br0'/>
  <model type='virtio'/>
</interface>


KVM使用NAT联网并为VM配置iptables端口转发


bro 10.128.128.6
virbr0 192.168.122.1
vm 192.168.122.173

vim /etc/sysconfig/network-scripts/ifcfg-eth0
DEVICE="eth0"
ONBOOT="yes"
TYPE=Ethernet
NM_CONTROLLED=no
BOOTPROTO="none"
IPADDR=192.168.122.173
NETMASK=255.255.255.0
GATEWAY=192.168.122.1

# 开启主机路由
vi /etc/sysctl.conf
net.ipv4.ip_forward = 1

sysctl -p
##############################################################################################
iptables -vnL FORWARD --line-number

# VM -> Internet(IP伪装)(SNAT)
# iptables -t nat -A POSTROUTING -o br0 -j MASQUERADE
or
# iptables -t nat -A POSTROUTING -o br0 -j SNAT --to-source 10.128.128.6
# iptables-save -t filter
# Generated by iptables-save v1.4.7 on Sun Aug 27 21:11:36 2017
*filter
:INPUT ACCEPT [32774:4290638]
:FORWARD ACCEPT [37:3108]
:OUTPUT ACCEPT [30753:6644732]
COMMIT
# Completed on Sun Aug 27 21:11:36 2017
#
# iptables-save -t nat
# Generated by iptables-save v1.4.7 on Sun Aug 27 21:11:40 2017
*nat
:PREROUTING ACCEPT [10:639]
:POSTROUTING ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
-A POSTROUTING -o br0 -j MASQUERADE
COMMIT
# Completed on Sun Aug 27 21:11:40 2017
#
##############################################################################################
# Internet -> VM
# iptables -t nat -A PREROUTING -i br0 -p tcp --dport 8283 -j DNAT --to-destination 192.168.122.173:22
# iptables-save -t nat
# Generated by iptables-save v1.4.7 on Sun Aug 27 21:43:20 2017
*nat
:PREROUTING ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
-A PREROUTING -i br0 -p tcp -m tcp --dport 8283 -j DNAT --to-destination 192.168.122.173:22
-A POSTROUTING -o br0 -j MASQUERADE
COMMIT
# Completed on Sun Aug 27 21:43:20 2017
#

[root@server-1118 ~]# ssh root@10.128.128.6 -p 8283
The authenticity of host '[10.128.128.6]:8283 ([10.128.128.6]:8283)' can't be established.
ECDSA key fingerprint is 07:49:d2:5b:83:b3:a3:fa:6a:d1:03:b3:0a:b4:dc:a8.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '[10.128.128.6]:8283' (ECDSA) to the list of known hosts.
root@10.128.128.6's password:
Last login: Sun Aug 27 07:51:26 2017
[root@localhost ~]#
[root@localhost ~]# ifconfig -a
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.122.173  netmask 255.255.255.0  broadcast 192.168.122.255
        inet6 fe80::5054:ff:fe59:200c  prefixlen 64  scopeid 0x20<link>
        ether 52:54:00:59:20:0c  txqueuelen 1000  (Ethernet)
        RX packets 69534  bytes 133721222 (127.5 MiB)
        RX errors 0  dropped 10  overruns 0  frame 0
        TX packets 34272  bytes 2314362 (2.2 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1  (Local Loopback)
        RX packets 612  bytes 53052 (51.8 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 612  bytes 53052 (51.8 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
[root@localhost ~]#






KVM网络相关命令


##################### 默认网络设置 #####################
[root@localhost ~]# virsh net-list
Name                 State      Autostart     Persistent
----------------------------------------------------------
default              active     yes           yes
[root@localhost ~]#
[root@localhost ~]# virsh net-dumpxml default
<network connections='1'>
  <name>default</name>
  <uuid>51fd2ef1-9a3c-47f5-9b3c-dace21b0a21c</uuid>
  <forward mode='nat'>
    <nat>
      <port start='1024' end='65535'/>
    </nat>
  </forward>
  <bridge name='virbr0' stp='on' delay='0'/>
  <mac address='52:54:00:10:2b:fc'/>
  <ip address='192.168.122.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.122.2' end='192.168.122.254'/>
    </dhcp>
  </ip>
</network>
[root@localhost ~]#
[root@localhost ~]# cat /etc/libvirt/qemu/networks/default.xml
<!--
WARNING: THIS IS AN AUTO-GENERATED FILE. CHANGES TO IT ARE LIKELY TO BE
OVERWRITTEN AND LOST. Changes to this xml configuration should be made using:
  virsh net-edit default
or other application using the libvirt API.
-->
<network>
  <name>default</name>
  <uuid>51fd2ef1-9a3c-47f5-9b3c-dace21b0a21c</uuid>
  <forward mode='nat'/>
  <bridge name='virbr0' stp='on' delay='0'/>
  <mac address='52:54:00:10:2b:fc'/>
  <ip address='192.168.122.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.122.2' end='192.168.122.254'/>
    </dhcp>
  </ip>
</network>
[root@localhost ~]#
[root@localhost ~]# ifconfig -a
enp0s25: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.10.222  netmask 255.255.254.0  broadcast 192.168.11.255
        inet6 fe80::8668:3d77:497e:9025  prefixlen 64  scopeid 0x20<link>
        ether 28:d2:44:51:ac:67  txqueuelen 1000  (Ethernet)
        RX packets 115209  bytes 10252240 (9.7 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 196452  bytes 232895909 (222.1 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 20  memory 0xf0600000-f0620000  
lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1  (Local Loopback)
        RX packets 156896  bytes 229075488 (218.4 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 156896  bytes 229075488 (218.4 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
virbr0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.122.1  netmask 255.255.255.0  broadcast 192.168.122.255
        ether 52:54:00:10:2b:fc  txqueuelen 1000  (Ethernet)
        RX packets 133  bytes 12033 (11.7 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 132  bytes 16986 (16.5 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
virbr0-nic: flags=4098<BROADCAST,MULTICAST>  mtu 1500
        ether 52:54:00:10:2b:fc  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
vnet0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::fc54:ff:fef9:e985  prefixlen 64  scopeid 0x20<link>
        ether fe:54:00:f9:e9:85  txqueuelen 1000  (Ethernet)
        RX packets 133  bytes 13895 (13.5 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 266  bytes 24186 (23.6 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
wlp3s0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether 5a:e6:fd:66:65:b5  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
[root@localhost ~]#

##################### 自定义NAT网络 #####################

# virsh net-destroy default  # destroy (stop) a network
Network default destroyed
# virsh net-undefine default  # undefine an inactive network
Network default has been undefined
# cat default_net.xml
<network connections='1'>
  <name>default</name>
  <forward mode='nat'>
    <nat>
      <port start='1024' end='65535'/>
    </nat>
  </forward>
  <bridge name='virbr0' stp='on' delay='0'/>
  <mac address='52:54:00:49:af:87'/>
  <ip address='192.168.122.1' netmask='255.255.255.0'>
    <dhcp>
        <range start='192.168.122.2' end='192.168.122.254'/>
        <host mac='52:50:0c:7a:20:01' name='rms01' ip='192.168.122.101'/>
            <host mac='52:50:0c:7a:20:02' name='rms02' ip='192.168.122.102'/>
            <host mac='52:50:0c:7a:20:03' name='rms03' ip='192.168.122.103'/>
            <host mac='52:50:0c:7a:20:04' name='rms04' ip='192.168.122.104'/>
            <host mac='52:50:0c:7a:20:05' name='rms05' ip='192.168.122.105'/>
            <host mac='52:50:0c:7a:20:06' name='rms06' ip='192.168.122.106'/>
            <host mac='52:50:0c:7a:20:07' name='rms07' ip='192.168.122.107'/>
            <host mac='52:50:0c:7a:20:08' name='rms08' ip='192.168.122.108'/>
            <host mac='52:50:0c:7a:20:09' name='rms09' ip='192.168.122.109'/>
            <host mac='52:50:0c:7a:20:0a' name='rms10' ip='192.168.122.110'/>
            <host mac='52:50:0c:7a:20:0b' name='rms11' ip='192.168.122.111'/>
            <host mac='52:50:0c:7a:20:0c' name='rms12' ip='192.168.122.112'/>
            <host mac='52:50:0c:7a:20:0d' name='rms13' ip='192.168.122.113'/>
            <host mac='52:50:0c:7a:20:0e' name='rms14' ip='192.168.122.114'/>
            <host mac='52:50:0c:7a:20:0f' name='rms15' ip='192.168.122.115'/>
            <host mac='52:50:0c:7a:20:10' name='rms16' ip='192.168.122.116'/>
            <host mac='52:50:0c:7a:20:11' name='rms17' ip='192.168.122.117'/>
            <host mac='52:50:0c:7a:20:12' name='rms18' ip='192.168.122.118'/>
            <host mac='52:50:0c:7a:20:13' name='rms19' ip='192.168.122.119'/>
            <host mac='52:50:0c:7a:20:14' name='rms20' ip='192.168.122.120'/>
    </dhcp>
  </ip>
</network>
#
# virsh net-define default_net.xml  # define (but don't start) a network from an XML file
Network default defined from default_net.xml
# virsh net-autostart default  # autostart a network
Network default marked as autostarted
#
# service libvirtd restart
#

##################### 自定义bridge网络 #####################

[root@server-1116 ~]# virsh net-dumpxml bridge
<network connections='1'>
  <name>bridge</name>
  <uuid>53236fab-521e-a095-6a22-89845bdea872</uuid>
  <forward mode='bridge'/>
  <bridge name='br0' />
</network>
[root@server-1116 ~]#
[root@server-1116 ~]# cat /etc/libvirt/qemu/networks/bridge.xml
<!--
WARNING: THIS IS AN AUTO-GENERATED FILE. CHANGES TO IT ARE LIKELY TO BE
OVERWRITTEN AND LOST. Changes to this xml configuration should be made using:
  virsh net-edit bridge
or other application using the libvirt API.
-->
<network>
  <name>bridge</name>
  <uuid>53236fab-521e-a095-6a22-89845bdea872</uuid>
  <forward mode='bridge'/>
  <bridge name='br0' />
</network>
[root@server-1116 ~]#




宿主机信息：


[root@localhost kvm]# yum install tigervnc-server
[root@localhost kvm]# yum install tigervnc

[root@localhost ~]# iptables-save -t nat
# Generated by iptables-save v1.4.21 on Sat Sep 16 06:05:41 2017
*nat
:PREROUTING ACCEPT [648:100749]
:INPUT ACCEPT [1:52]
:OUTPUT ACCEPT [70:4887]
:POSTROUTING ACCEPT [70:4887]
:OUTPUT_direct - [0:0]
:POSTROUTING_ZONES - [0:0]
:POSTROUTING_ZONES_SOURCE - [0:0]
:POSTROUTING_direct - [0:0]
:POST_public - [0:0]
:POST_public_allow - [0:0]
:POST_public_deny - [0:0]
:POST_public_log - [0:0]
:PREROUTING_ZONES - [0:0]
:PREROUTING_ZONES_SOURCE - [0:0]
:PREROUTING_direct - [0:0]
:PRE_public - [0:0]
:PRE_public_allow - [0:0]
:PRE_public_deny - [0:0]
:PRE_public_log - [0:0]
-A PREROUTING -j PREROUTING_direct
-A PREROUTING -j PREROUTING_ZONES_SOURCE
-A PREROUTING -j PREROUTING_ZONES
-A OUTPUT -j OUTPUT_direct
-A POSTROUTING -j POSTROUTING_direct
-A POSTROUTING -j POSTROUTING_ZONES_SOURCE
-A POSTROUTING -j POSTROUTING_ZONES
-A POSTROUTING_ZONES -o enp0s25 -g POST_public
-A POSTROUTING_ZONES -g POST_public
-A POST_public -j POST_public_log
-A POST_public -j POST_public_deny
-A POST_public -j POST_public_allow
-A PREROUTING_ZONES -i enp0s25 -g PRE_public
-A PREROUTING_ZONES -g PRE_public
-A PRE_public -j PRE_public_log
-A PRE_public -j PRE_public_deny
-A PRE_public -j PRE_public_allow
COMMIT
# Completed on Sat Sep 16 06:05:41 2017
[root@localhost ~]#
[root@localhost ~]# iptables-save -t filter
# Generated by iptables-save v1.4.21 on Sat Sep 16 06:06:41 2017
*filter
:INPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [21349:990857]
:FORWARD_IN_ZONES - [0:0]
:FORWARD_IN_ZONES_SOURCE - [0:0]
:FORWARD_OUT_ZONES - [0:0]
:FORWARD_OUT_ZONES_SOURCE - [0:0]
:FORWARD_direct - [0:0]
:FWDI_public - [0:0]
:FWDI_public_allow - [0:0]
:FWDI_public_deny - [0:0]
:FWDI_public_log - [0:0]
:FWDO_public - [0:0]
:FWDO_public_allow - [0:0]
:FWDO_public_deny - [0:0]
:FWDO_public_log - [0:0]
:INPUT_ZONES - [0:0]
:INPUT_ZONES_SOURCE - [0:0]
:INPUT_direct - [0:0]
:IN_public - [0:0]
:IN_public_allow - [0:0]
:IN_public_deny - [0:0]
:IN_public_log - [0:0]
:OUTPUT_direct - [0:0]
-A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A INPUT -i lo -j ACCEPT
-A INPUT -j INPUT_direct
-A INPUT -j INPUT_ZONES_SOURCE
-A INPUT -j INPUT_ZONES
-A INPUT -m conntrack --ctstate INVALID -j DROP
-A INPUT -j REJECT --reject-with icmp-host-prohibited
-A FORWARD -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -i lo -j ACCEPT
-A FORWARD -j FORWARD_direct
-A FORWARD -j FORWARD_IN_ZONES_SOURCE
-A FORWARD -j FORWARD_IN_ZONES
-A FORWARD -j FORWARD_OUT_ZONES_SOURCE
-A FORWARD -j FORWARD_OUT_ZONES
-A FORWARD -m conntrack --ctstate INVALID -j DROP
-A FORWARD -j REJECT --reject-with icmp-host-prohibited
-A OUTPUT -j OUTPUT_direct
-A FORWARD_IN_ZONES -i enp0s25 -g FWDI_public
-A FORWARD_IN_ZONES -g FWDI_public
-A FORWARD_OUT_ZONES -o enp0s25 -g FWDO_public
-A FORWARD_OUT_ZONES -g FWDO_public
-A FWDI_public -j FWDI_public_log
-A FWDI_public -j FWDI_public_deny
-A FWDI_public -j FWDI_public_allow
-A FWDI_public -p icmp -j ACCEPT
-A FWDO_public -j FWDO_public_log
-A FWDO_public -j FWDO_public_deny
-A FWDO_public -j FWDO_public_allow
-A INPUT_ZONES -i enp0s25 -g IN_public
-A INPUT_ZONES -g IN_public
-A IN_public -j IN_public_log
-A IN_public -j IN_public_deny
-A IN_public -j IN_public_allow
-A IN_public -p icmp -j ACCEPT
-A IN_public_allow -p tcp -m tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT
COMMIT
# Completed on Sat Sep 16 06:06:41 2017
[root@localhost ~]#
[root@localhost ~]# iptables-save -t mangle
# Generated by iptables-save v1.4.21 on Sat Sep 16 06:07:16 2017
*mangle
:PREROUTING ACCEPT [23559:62090511]
:INPUT ACCEPT [23558:62090183]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [21619:1033989]
:POSTROUTING ACCEPT [21619:1033989]
:FORWARD_direct - [0:0]
:INPUT_direct - [0:0]
:OUTPUT_direct - [0:0]
:POSTROUTING_direct - [0:0]
:PREROUTING_ZONES - [0:0]
:PREROUTING_ZONES_SOURCE - [0:0]
:PREROUTING_direct - [0:0]
:PRE_public - [0:0]
:PRE_public_allow - [0:0]
:PRE_public_deny - [0:0]
:PRE_public_log - [0:0]
-A PREROUTING -j PREROUTING_direct
-A PREROUTING -j PREROUTING_ZONES_SOURCE
-A PREROUTING -j PREROUTING_ZONES
-A INPUT -j INPUT_direct
-A FORWARD -j FORWARD_direct
-A OUTPUT -j OUTPUT_direct
-A POSTROUTING -j POSTROUTING_direct
-A PREROUTING_ZONES -i enp0s25 -g PRE_public
-A PREROUTING_ZONES -g PRE_public
-A PRE_public -j PRE_public_log
-A PRE_public -j PRE_public_deny
-A PRE_public -j PRE_public_allow
COMMIT
# Completed on Sat Sep 16 06:07:16 2017
[root@localhost ~]#
[root@localhost ~]# ip address
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN qlen 1
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: enp0s25: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 28:d2:44:51:ac:67 brd ff:ff:ff:ff:ff:ff
    inet 192.168.10.222/23 brd 192.168.11.255 scope global dynamic enp0s25
       valid_lft 3266sec preferred_lft 3266sec
    inet6 fe80::8668:3d77:497e:9025/64 scope link
       valid_lft forever preferred_lft forever
3: wlp3s0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN qlen 1000
    link/ether 2a:81:3d:f6:0d:9f brd ff:ff:ff:ff:ff:ff
[root@localhost ~]#
[root@localhost ~]# systemctl status  firewalld.service
● firewalld.service - firewalld - dynamic firewall daemon
   Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; vendor preset: enabled)
   Active: active (running) since Sat 2017-09-16 05:57:19 EDT; 12min ago
     Docs: man:firewalld(1)
Main PID: 767 (firewalld)
   CGroup: /system.slice/firewalld.service
           └─767 /usr/bin/python -Es /usr/sbin/firewalld --nofork --nopid
Sep 16 05:57:19 localhost.localdomain systemd[1]: Starting firewalld - dynamic firewall daemon...
Sep 16 05:57:19 localhost.localdomain systemd[1]: Started firewalld - dynamic firewall daemon.
[root@localhost ~]# systemctl stop firewalld.service
[root@localhost ~]# systemctl status  firewalld.service
● firewalld.service - firewalld - dynamic firewall daemon
   Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; vendor preset: enabled)
   Active: inactive (dead) since Sat 2017-09-16 06:10:00 EDT; 1s ago
     Docs: man:firewalld(1)
Main PID: 767 (code=exited, status=0/SUCCESS)
Sep 16 05:57:19 localhost.localdomain systemd[1]: Starting firewalld - dynamic firewall daemon...
Sep 16 05:57:19 localhost.localdomain systemd[1]: Started firewalld - dynamic firewall daemon.
Sep 16 06:09:59 localhost.localdomain systemd[1]: Stopping firewalld - dynamic firewall daemon...
Sep 16 06:10:00 localhost.localdomain systemd[1]: Stopped firewalld - dynamic firewall daemon.
[root@localhost ~]#
[root@localhost ~]# yum install qemu-kvm qemu-img libvirt
[root@localhost ~]# yum install libvirt-python virt-manager virt-install libvirt-client
[root@localhost ~]# systemctl status libvirtd.service
● libvirtd.service - Virtualization daemon
   Loaded: loaded (/usr/lib/systemd/system/libvirtd.service; enabled; vendor preset: enabled)
   Active: inactive (dead)
     Docs: man:libvirtd(8)
http://libvirt.org
[root@localhost ~]# systemctl start libvirtd.service
[root@localhost ~]# systemctl status libvirtd.service
● libvirtd.service - Virtualization daemon
   Loaded: loaded (/usr/lib/systemd/system/libvirtd.service; enabled; vendor preset: enabled)
   Active: active (running) since Sat 2017-09-16 06:11:32 EDT; 1s ago
     Docs: man:libvirtd(8)
http://libvirt.org
Main PID: 12027 (libvirtd)
   CGroup: /system.slice/libvirtd.service
           ├─12027 /usr/sbin/libvirtd
           ├─12123 /usr/sbin/dnsmasq --conf-file=/var/lib/libvirt/dnsmasq/default.conf --leasefile-ro --dhcp-script=/usr/libexec/libvirt_leaseshelper
           └─12124 /usr/sbin/dnsmasq --conf-file=/var/lib/libvirt/dnsmasq/default.conf --leasefile-ro --dhcp-script=/usr/libexec/libvirt_leaseshelper
Sep 16 06:11:32 localhost.localdomain systemd[1]: Starting Virtualization daemon...
Sep 16 06:11:32 localhost.localdomain systemd[1]: Started Virtualization daemon.
Sep 16 06:11:33 localhost.localdomain dnsmasq[12123]: started, version 2.66 cachesize 150
Sep 16 06:11:33 localhost.localdomain dnsmasq[12123]: compile time options: IPv6 GNU-getopt DBus no-i18n IDN DHCP DHCPv6 no-Lua TFTP no-conntrack ipset auth
Sep 16 06:11:33 localhost.localdomain dnsmasq-dhcp[12123]: DHCP, IP range 192.168.122.2 -- 192.168.122.254, lease time 1h
Sep 16 06:11:33 localhost.localdomain dnsmasq[12123]: reading /etc/resolv.conf
Sep 16 06:11:33 localhost.localdomain dnsmasq[12123]: using nameserver 192.168.55.6#53
Sep 16 06:11:33 localhost.localdomain dnsmasq[12123]: read /etc/hosts - 2 addresses
Sep 16 06:11:33 localhost.localdomain dnsmasq[12123]: read /var/lib/libvirt/dnsmasq/default.addnhosts - 0 addresses
Sep 16 06:11:33 localhost.localdomain dnsmasq-dhcp[12123]: read /var/lib/libvirt/dnsmasq/default.hostsfile
[root@localhost ~]#
[root@localhost ~]# systemctl status  firewalld.service
● firewalld.service - firewalld - dynamic firewall daemon
   Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; vendor preset: enabled)
   Active: inactive (dead) since Sat 2017-09-16 06:10:00 EDT; 1min 44s ago
     Docs: man:firewalld(1)
Main PID: 767 (code=exited, status=0/SUCCESS)
Sep 16 05:57:19 localhost.localdomain systemd[1]: Starting firewalld - dynamic firewall daemon...
Sep 16 05:57:19 localhost.localdomain systemd[1]: Started firewalld - dynamic firewall daemon.
Sep 16 06:09:59 localhost.localdomain systemd[1]: Stopping firewalld - dynamic firewall daemon...
Sep 16 06:10:00 localhost.localdomain systemd[1]: Stopped firewalld - dynamic firewall daemon.
[root@localhost ~]#
[root@localhost ~]# ip address
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN qlen 1
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: enp0s25: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 28:d2:44:51:ac:67 brd ff:ff:ff:ff:ff:ff
    inet 192.168.10.222/23 brd 192.168.11.255 scope global dynamic enp0s25
       valid_lft 2974sec preferred_lft 2974sec
    inet6 fe80::8668:3d77:497e:9025/64 scope link
       valid_lft forever preferred_lft forever
3: wlp3s0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN qlen 1000
    link/ether 16:2b:f2:07:bf:44 brd ff:ff:ff:ff:ff:ff
4: virbr0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN qlen 1000
    link/ether 52:54:00:10:2b:fc brd ff:ff:ff:ff:ff:ff
    inet 192.168.122.1/24 brd 192.168.122.255 scope global virbr0
       valid_lft forever preferred_lft forever
5: virbr0-nic: <BROADCAST,MULTICAST> mtu 1500 qdisc pfifo_fast master virbr0 state DOWN qlen 1000
    link/ether 52:54:00:10:2b:fc brd ff:ff:ff:ff:ff:ff
[root@localhost ~]#
[root@localhost ~]# iptables-save -t nat
# Generated by iptables-save v1.4.21 on Sat Sep 16 06:13:07 2017
*nat
:PREROUTING ACCEPT [10:1359]
:INPUT ACCEPT [10:1359]
:OUTPUT ACCEPT [22:1684]
:POSTROUTING ACCEPT [22:1684]
-A POSTROUTING -s 192.168.122.0/24 -d 224.0.0.0/24 -j RETURN
-A POSTROUTING -s 192.168.122.0/24 -d 255.255.255.255/32 -j RETURN
-A POSTROUTING -s 192.168.122.0/24 ! -d 192.168.122.0/24 -p tcp -j MASQUERADE --to-ports 1024-65535
-A POSTROUTING -s 192.168.122.0/24 ! -d 192.168.122.0/24 -p udp -j MASQUERADE --to-ports 1024-65535
-A POSTROUTING -s 192.168.122.0/24 ! -d 192.168.122.0/24 -j MASQUERADE
COMMIT
# Completed on Sat Sep 16 06:13:07 2017
[root@localhost ~]#
[root@localhost ~]#
[root@localhost ~]# iptables-save -t filter
# Generated by iptables-save v1.4.21 on Sat Sep 16 06:13:13 2017
*filter
:INPUT ACCEPT [497:59663]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [189:28264]
-A INPUT -i virbr0 -p udp -m udp --dport 53 -j ACCEPT
-A INPUT -i virbr0 -p tcp -m tcp --dport 53 -j ACCEPT
-A INPUT -i virbr0 -p udp -m udp --dport 67 -j ACCEPT
-A INPUT -i virbr0 -p tcp -m tcp --dport 67 -j ACCEPT
-A FORWARD -d 192.168.122.0/24 -o virbr0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -s 192.168.122.0/24 -i virbr0 -j ACCEPT
-A FORWARD -i virbr0 -o virbr0 -j ACCEPT
-A FORWARD -o virbr0 -j REJECT --reject-with icmp-port-unreachable
-A FORWARD -i virbr0 -j REJECT --reject-with icmp-port-unreachable
-A OUTPUT -o virbr0 -p udp -m udp --dport 68 -j ACCEPT
COMMIT
# Completed on Sat Sep 16 06:13:13 2017
[root@localhost ~]#
[root@localhost ~]# iptables-save -t mangle
# Generated by iptables-save v1.4.21 on Sat Sep 16 06:13:34 2017
*mangle
:PREROUTING ACCEPT [606:71980]
:INPUT ACCEPT [606:71980]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [226:33300]
:POSTROUTING ACCEPT [226:33300]
-A POSTROUTING -o virbr0 -p udp -m udp --dport 68 -j CHECKSUM --checksum-fill
COMMIT
# Completed on Sat Sep 16 06:13:34 2017
[root@localhost ~]#
[root@localhost kvm]# pwd
/kvm
[root@localhost kvm]# ll
total 696520
-rwxrwxrwx. 1 qemu qemu 713031680 Sep 16 06:17 CentOS-7-x86_64-Minimal-1611.iso
-rwxrwxrwx. 1 qemu qemu    197632 Sep 16 06:15 disk.img
-rwxrwxrwx. 1 qemu qemu      1384 Sep 16 06:17 origin.xml
[root@localhost kvm]#

[root@localhost kvm]# virsh list --all
Id    Name                           State
----------------------------------------------------
[root@localhost kvm]#
[root@localhost kvm]# virsh list --all
Id    Name                           State
----------------------------------------------------
[root@localhost kvm]# virsh define origin.xml
Domain origin defined from origin.xml
[root@localhost kvm]# virsh list --all
Id    Name                           State
----------------------------------------------------
-     origin                         shut off
[root@localhost kvm]#



创建KVM虚拟机的步骤：
1、创建虚拟机磁盘
2、编写虚拟机配置文件

	* 
配置虚拟机使用的硬盘
	* 
配置cdrom设备
	* 
配置指定了虚拟机的网卡信息
	* 
配置虚拟机使用的图形设备的信息


3、定义虚拟机
4、启动虚拟机
5、启动 virt-manager 
修改 Details -> Display VNC -> Keymap
修改引导顺序
6、启动网卡
7、使用固定IP修改网卡配置





KVM采用纯命令行界面安装






#创建guest所需的磁盘
qemu-img create -f qcow2 /img/os/rms-test-05.img 30G

# 命令行界面安装KVM虚拟机
virt-install --name=rms-test-05 --ram=8192 --vcpus=4 --os-type=linux --location=/img/os/CentOS-7-x86_64-Minimal-1611.iso --disk path=/img/os/rms-test-05.img,format=qcow2 --network network=default --graphics none --extra-args='console=tty0 console=ttyS0,115200n8 serial'
Starting install...
Retrieving file .treeinfo...                                                                                                                                                                                                                           |  732 B     00:00 ...
Retrieving file vmlinuz...                                                                                                                                                                                                                             |  10 MB     00:00 ...
Retrieving file initrd.img...                                                                                                                                                                                                                          |  83 MB     00:00 ...
Creating domain...                                                                                                                                                                                                                                     |    0 B     00:00     
Connected to domain rms-test-05
Escape character is ^]
[1;256r
Google, Inc.
Serial Graphics Adapter 12/07/11
SGABIOS $Id: sgabios.S 8 2010-04-22 00:03:40Z nlaredo $ (mockbuild@c6b18n1.dev.centos.org) Wed Dec  7 17:04:47 UTC 2011
Term: 0x56
4 0
SeaBIOS (version seabios-0.6.1.2-30.el6)
Machine UUID ca04c347-ee04-961c-fae5-ecdebec66653
gPXE (http://etherboot.org) - 00:03.0 C100 PCI2.10 PnP BBS PMMDFE0@10 C100
                                                                               
Probing EDD (edd=off to disable)... ok
[    0.000000] Initializing cgroup subsys cpuset
[    0.000000] Initializing cgroup subsys cpu
[    0.000000] Initializing cgroup subsys cpuacct
[    0.000000] Linux version 3.10.0-514.el7.x86_64 (builder@kbuilder.dev.centos.org) (gcc version 4.8.5 20150623 (Red Hat 4.8.5-11) (GCC) ) #1 SMP Tue Nov 22 16:42:41 UTC 2016
[    0.000000] Command line:  console=tty0 console=ttyS0,115200n8 serial
[    0.000000] Disabled fast string operations
[    0.000000] e820: BIOS-provided physical RAM map:
[    0.000000] BIOS-e820: [mem 0x0000000000000000-0x000000000009efff] usable
[    0.000000] BIOS-e820: [mem 0x000000000009f000-0x000000000009ffff] reserved
[    0.000000] BIOS-e820: [mem 0x00000000000f0000-0x00000000000fffff] reserved
[    0.000000] BIOS-e820: [mem 0x0000000000100000-0x00000000dfffcfff] usable
[    0.000000] BIOS-e820: [mem 0x00000000dfffd000-0x00000000dfffffff] reserved
[    0.000000] BIOS-e820: [mem 0x00000000fffbc000-0x00000000ffffffff] reserved
[    0.000000] BIOS-e820: [mem 0x0000000100000000-0x000000021fffffff] usable
[    0.000000] NX (Execute Disable) protection: active
[    0.000000] SMBIOS 2.4 present.
[    0.000000] Hypervisor detected: KVM
[    0.000000] e820: last_pfn = 0x220000 max_arch_pfn = 0x400000000
[    0.000000] PAT not supported by CPU.
[    0.000000] e820: last_pfn = 0xdfffd max_arch_pfn = 0x400000000
[    0.000000] found SMP MP-table at [mem 0x000fda10-0x000fda1f] mapped at [ffff8800000fda10]
[    0.000000] RAMDISK: [mem 0x7d6a2000-0x7fffffff]
[    0.000000] ACPI: RSDP 00000000000fd9c0 00014 (v00 BOCHS )
[    0.000000] ACPI: RSDT 00000000dfffd470 00034 (v01 BOCHS  BXPCRSDT 00000001 BXPC 00000001)
[    0.000000] ACPI: FACP 00000000dffffda0 00074 (v01 BOCHS  BXPCFACP 00000001 BXPC 00000001)
[    0.000000] ACPI: DSDT 00000000dfffd890 024A2 (v01   BXPC   BXDSDT 00000001 INTL 20090123)
[    0.000000] ACPI: FACS 00000000dffffd40 00040
[    0.000000] ACPI: SSDT 00000000dfffd6c0 001C1 (v01 BOCHS  BXPCSSDT 00000001 BXPC 00000001)
[    0.000000] ACPI: APIC 00000000dfffd5c0 00090 (v01 BOCHS  BXPCAPIC 00000001 BXPC 00000001)
[    0.000000] ACPI: SSDT 00000000dfffd4b0 0010F (v01   BXPC BXSSDTPC 00000001 INTL 20090123)
[    0.000000] No NUMA configuration found
[    0.000000] Faking a node at [mem 0x0000000000000000-0x000000021fffffff]
[    0.000000] Initmem setup node 0 [mem 0x00000000-0x21fffffff]
[    0.000000]   NODE_DATA [mem 0x21ffd3000-0x21fff9fff]
[    0.000000] kvm-clock: Using msrs 4b564d01 and 4b564d00
[    0.000000] kvm-clock: cpu 0, msr 2:1ff83001, primary cpu clock
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x00001000-0x00ffffff]
[    0.000000]   DMA32    [mem 0x01000000-0xffffffff]
[    0.000000]   Normal   [mem 0x100000000-0x21fffffff]
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x00001000-0x0009efff]
[    0.000000]   node   0: [mem 0x00100000-0xdfffcfff]
[    0.000000]   node   0: [mem 0x100000000-0x21fffffff]
[    0.000000] ACPI: PM-Timer IO Port: 0xb008
[    0.000000] ACPI: LAPIC (acpi_id[0x00] lapic_id[0x00] enabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x01] lapic_id[0x01] enabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x02] lapic_id[0x02] enabled)
[    0.000000] ACPI: LAPIC (acpi_id[0x03] lapic_id[0x03] enabled)
[    0.000000] ACPI: LAPIC_NMI (acpi_id[0xff] dfl dfl lint[0x1])
[    0.000000] ACPI: IOAPIC (id[0x00] address[0xfec00000] gsi_base[0])
[    0.000000] IOAPIC[0]: apic_id 0, version 17, address 0xfec00000, GSI 0-23
[    0.000000] ACPI: INT_SRC_OVR (bus 0 bus_irq 0 global_irq 2 dfl dfl)
[    0.000000] ACPI: INT_SRC_OVR (bus 0 bus_irq 5 global_irq 5 high level)
[    0.000000] ACPI: INT_SRC_OVR (bus 0 bus_irq 9 global_irq 9 high level)
[    0.000000] ACPI: INT_SRC_OVR (bus 0 bus_irq 10 global_irq 10 high level)
[    0.000000] ACPI: INT_SRC_OVR (bus 0 bus_irq 11 global_irq 11 high level)
[    0.000000] Using ACPI (MADT) for SMP configuration information
[    0.000000] smpboot: Allowing 4 CPUs, 0 hotplug CPUs
[    0.000000] PM: Registered nosave memory: [mem 0x0009f000-0x0009ffff]
[    0.000000] PM: Registered nosave memory: [mem 0x000a0000-0x000effff]
[    0.000000] PM: Registered nosave memory: [mem 0x000f0000-0x000fffff]
[    0.000000] PM: Registered nosave memory: [mem 0xdfffd000-0xdfffffff]
[    0.000000] PM: Registered nosave memory: [mem 0xe0000000-0xfffbbfff]
[    0.000000] PM: Registered nosave memory: [mem 0xfffbc000-0xffffffff]
[    0.000000] e820: [mem 0xe0000000-0xfffbbfff] available for PCI devices
[    0.000000] Booting paravirtualized kernel on KVM
[    0.000000] setup_percpu: NR_CPUS:5120 nr_cpumask_bits:4 nr_cpu_ids:4 nr_node_ids:1
[    0.000000] PERCPU: Embedded 33 pages/cpu @ffff88021fc00000 s96728 r8192 d30248 u524288
[    0.000000] kvm-stealtime: cpu 0, msr 21fc0f3c0
[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 2064262
[    0.000000] Policy zone: Normal
[    0.000000] Kernel command line:  console=tty0 console=ttyS0,115200n8 serial
[    0.000000] PID hash table entries: 4096 (order: 3, 32768 bytes)
[    0.000000] Memory: 5773808k/8912896k available (6764k kernel code, 524692k absent, 256864k reserved, 4433k data, 1680k init)
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=4, Nodes=1
[    0.000000] Hierarchical RCU implementation.
[    0.000000]     RCU restricting CPUs from NR_CPUS=5120 to nr_cpu_ids=4.
[    0.000000] NR_IRQS:327936 nr_irqs:456 0
[    0.000000] Console: colour dummy device 80x25
[    0.000000] console [tty0] enabled
[    0.000000] console [ttyS0] enabled
[    0.000000] allocated 33554432 bytes of page_cgroup
[    0.000000] please try 'cgroup_disable=memory' option if you don't want memory cgroups
[    0.000000] tsc: Detected 2593.748 MHz processor
[    0.002000] Calibrating delay loop (skipped) preset value.. 5187.49 BogoMIPS (lpj=2593748)
[    0.002005] pid_max: default: 32768 minimum: 301
[    0.002509] Security Framework initialized
[    0.003009] SELinux:  Initializing.
[    0.004780] Dentry cache hash table entries: 1048576 (order: 11, 8388608 bytes)
[    0.009009] Inode-cache hash table entries: 524288 (order: 10, 4194304 bytes)
[    0.010957] Mount-cache hash table entries: 4096
[    0.011199] Initializing cgroup subsys memory
[    0.012010] Initializing cgroup subsys devices
[    0.012436] Initializing cgroup subsys freezer
[    0.012867] Initializing cgroup subsys net_cls
[    0.013004] Initializing cgroup subsys blkio
[    0.013421] Initializing cgroup subsys perf_event
[    0.014005] Initializing cgroup subsys hugetlb
[    0.014426] Initializing cgroup subsys pids
[    0.015004] Initializing cgroup subsys net_prio
[    0.015545] Disabled fast string operations
[    0.016026] mce: CPU supports 10 MCE banks
[    0.016530] Last level iTLB entries: 4KB 0, 2MB 0, 4MB 0
[    0.017004] Last level dTLB entries: 4KB 0, 2MB 0, 4MB 0
[    0.017499] tlb_flushall_shift: 6
[    0.018085] Freeing SMP alternatives: 28k freed
[    0.023588] ACPI: Core revision 20130517
[    0.025057] ACPI: All ACPI Tables successfully acquired
[    0.025656] ftrace: allocating 25811 entries in 101 pages
[    0.035024] smpboot: Max logical packages: 4
[    0.035450] smpboot: APIC(0) Converting physical 0 to logical package 0
[    0.036004] smpboot: APIC(1) Converting physical 1 to logical package 1
[    0.036633] smpboot: APIC(2) Converting physical 2 to logical package 2
[    0.037003] smpboot: APIC(3) Converting physical 3 to logical package 3
[    0.039636] ..TIMER: vector=0x30 apic1=0 pin1=2 apic2=-1 pin2=-1
[    0.040002] smpboot: CPU0: Intel QEMU Virtual CPU version (cpu64-rhel6) (fam: 06, model: 0d, stepping: 03)
[    0.042000] Performance Events: Broken PMU hardware detected, using software events only.
[    0.042000] Failed to access perfctr msr (MSR c2 is 0)
[    0.044045] smpboot: Booting Node   0, Processors  #1[    0.002000] kvm-clock: cpu 1, msr 2:1ff83041, secondary cpu clock
[    0.002000] Disabled fast string operations
[    0.299016] kvm-stealtime: cpu 1, msr 21fc8f3c0
#2[    0.002000] kvm-clock: cpu 2, msr 2:1ff83081, secondary cpu clock
[    0.002000] Disabled fast string operations
[    0.554009] kvm-stealtime: cpu 2, msr 21fd0f3c0
#3 OK
[    0.002000] kvm-clock: cpu 3, msr 2:1ff830c1, secondary cpu clock
[    0.002000] Disabled fast string operations
[    0.811035] Brought up 4 CPUs
[    0.811015] kvm-stealtime: cpu 3, msr 21fd8f3c0
[    0.811849] smpboot: Total of 4 processors activated (20749.98 BogoMIPS)
[    0.842636] node 0 initialised, 589383 pages in 30ms
[    0.844179] devtmpfs: initialized
[    0.849223] EVM: security.selinux
[    0.849562] EVM: security.ima
[    0.849889] EVM: security.capability
[    0.851390] atomic64 test passed for x86-64 platform with CX8 and with SSE
[    0.852006] pinctrl core: initialized pinctrl subsystem
[    0.852671] NET: Registered protocol family 16
[    0.853479] ACPI: bus type PCI registered
[    0.854004] acpiphp: ACPI Hot Plug PCI Controller Driver version: 0.5
[    0.854755] PCI: Using configuration type 1 for base access
[    0.859190] ACPI: Added _OSI(Module Device)
[    0.860004] ACPI: Added _OSI(Processor Device)
[    0.860443] ACPI: Added _OSI(3.0 _SCP Extensions)
[    0.861004] ACPI: Added _OSI(Processor Aggregator Device)
[    0.863891] ACPI: Interpreter enabled
[    0.864010] ACPI: (supports S0 S5)
[    0.864343] ACPI: Using IOAPIC for interrupt routing
[    0.865015] PCI: Using host bridge windows from ACPI; if necessary, use "pci=nocrs" and report a bug
[    0.868965] ACPI: PCI Root Bridge [PCI0] (domain 0000 [bus 00-ff])
[    0.869006] acpi PNP0A03:00: _OSC: OS supports [ASPM ClockPM Segments MSI]
[    0.870007] acpi PNP0A03:00: _OSC failed (AE_NOT_FOUND); disabling ASPM
[    0.870691] acpi PNP0A03:00: fail to add MMCONFIG information, can't access extended PCI configuration space under this bridge.
[    0.872188] acpiphp: Slot [1] registered
[    0.872605] acpiphp: Slot [2] registered
[    0.873032] acpiphp: Slot [3] registered
[    0.873420] acpiphp: Slot [4] registered
[    0.874007] acpiphp: Slot [5] registered
[    0.874411] acpiphp: Slot [6] registered
[    0.874824] acpiphp: Slot [7] registered
[    0.875018] acpiphp: Slot [8] registered
[    0.875428] acpiphp: Slot [9] registered
[    0.876020] acpiphp: Slot [10] registered
[    0.876435] acpiphp: Slot [11] registered
[    0.876874] acpiphp: Slot [12] registered
[    0.877019] acpiphp: Slot [13] registered
[    0.877438] acpiphp: Slot [14] registered
[    0.878019] acpiphp: Slot [15] registered
[    0.878412] acpiphp: Slot [16] registered
[    0.879026] acpiphp: Slot [17] registered
[    0.879452] acpiphp: Slot [18] registered
[    0.879888] acpiphp: Slot [19] registered
[    0.880019] acpiphp: Slot [20] registered
[    0.880420] acpiphp: Slot [21] registered
[    0.881019] acpiphp: Slot [22] registered
[    0.881439] acpiphp: Slot [23] registered
[    0.882013] acpiphp: Slot [24] registered
[    0.882449] acpiphp: Slot [25] registered
[    0.882866] acpiphp: Slot [26] registered
[    0.883019] acpiphp: Slot [27] registered
[    0.883434] acpiphp: Slot [28] registered
[    0.884019] acpiphp: Slot [29] registered
[    0.884435] acpiphp: Slot [30] registered
[    0.884855] acpiphp: Slot [31] registered
[    0.885293] PCI host bridge to bus 0000:00
[    0.886004] pci_bus 0000:00: root bus resource [bus 00-ff]
[    0.886539] pci_bus 0000:00: root bus resource [io  0x0000-0x0cf7 window]
[    0.887003] pci_bus 0000:00: root bus resource [io  0x0d00-0xffff window]
[    0.887660] pci_bus 0000:00: root bus resource [mem 0x000a0000-0x000bffff window]
[    0.888003] pci_bus 0000:00: root bus resource [mem 0xe0000000-0xfebfffff window]
[    0.890723] pci 0000:00:01.1: legacy IDE quirk: reg 0x10: [io  0x01f0-0x01f7]
[    0.891003] pci 0000:00:01.1: legacy IDE quirk: reg 0x14: [io  0x03f6]
[    0.892010] pci 0000:00:01.1: legacy IDE quirk: reg 0x18: [io  0x0170-0x0177]
[    0.892685] pci 0000:00:01.1: legacy IDE quirk: reg 0x1c: [io  0x0376]
[    0.893531] pci 0000:00:01.3: quirk: [io  0xb000-0xb03f] claimed by PIIX4 ACPI
[    0.894018] pci 0000:00:01.3: quirk: [io  0xb100-0xb10f] claimed by PIIX4 SMB
[    0.899667] ACPI: PCI Interrupt Link [LNKA] (IRQs 5 *10 11)
[    0.900275] ACPI: PCI Interrupt Link [LNKB] (IRQs 5 *10 11)
[    0.901073] ACPI: PCI Interrupt Link [LNKC] (IRQs 5 10 *11)
[    0.901767] ACPI: PCI Interrupt Link [LNKD] (IRQs 5 10 *11)
[    0.902209] ACPI: PCI Interrupt Link [LNKS] (IRQs *9)
[    0.903382] ACPI: Enabled 16 GPEs in block 00 to 0F
[    0.904016] vgaarb: loaded
[    0.904398] SCSI subsystem initialized
[    0.904811] ACPI: bus type USB registered
[    0.905020] usbcore: registered new interface driver usbfs
[    0.905576] usbcore: registered new interface driver hub
[    0.906089] usbcore: registered new device driver usb
[    0.907135] PCI: Using ACPI for IRQ routing
[    0.907795] NetLabel: Initializing
[    0.908003] NetLabel:  domain hash size = 128
[    0.908399] NetLabel:  protocols = UNLABELED CIPSOv4
[    0.909015] NetLabel:  unlabeled traffic allowed by default
[    0.909630] Switched to clocksource kvm-clock
[    0.914585] pnp: PnP ACPI init
[    0.914903] ACPI: bus type PNP registered
[    0.915780] pnp: PnP ACPI: found 5 devices
[    0.916198] ACPI: bus type PNP unregistered
[    0.927490] NET: Registered protocol family 2
[    0.928206] TCP established hash table entries: 65536 (order: 7, 524288 bytes)
[    0.929134] TCP bind hash table entries: 65536 (order: 8, 1048576 bytes)
[    0.929953] TCP: Hash tables configured (established 65536 bind 65536)
[    0.930628] TCP: reno registered
[    0.930966] UDP hash table entries: 4096 (order: 5, 131072 bytes)
[    0.931639] UDP-Lite hash table entries: 4096 (order: 5, 131072 bytes)
[    0.932361] NET: Registered protocol family 1
[    0.932796] pci 0000:00:00.0: Limiting direct PCI/PCI transfers
[    0.933416] pci 0000:00:01.0: PIIX3: Enabling Passive Release
[    0.933988] pci 0000:00:01.0: Activating ISA DMA hang workarounds
[    0.934847] ACPI: PCI Interrupt Link [LNKC] enabled at IRQ 11
[    0.936684] Unpacking initramfs...
[   11.112089] Freeing initrd memory: 42360k freed
[   11.131493] PCI-DMA: Using software bounce buffering for IO (SWIOTLB)
[   11.132941] software IO TLB [mem 0xdbffd000-0xdfffd000] (64MB) mapped at [ffff8800dbffd000-ffff8800dfffcfff]
[   11.136096] sha1_ssse3: Neither AVX nor AVX2 nor SSSE3/SHA-NI is available/usable.
[   11.137778] sha256_ssse3: Neither AVX nor SSSE3/SHA-NI is available/usable.
[   11.139577] futex hash table entries: 1024 (order: 4, 65536 bytes)
[   11.140913] Initialise system trusted keyring
[   11.141900] audit: initializing netlink socket (disabled)
[   11.143073] type=2000 audit(1511407594.418:1): initialized
[   11.193717] HugeTLB registered 2 MB page size, pre-allocated 0 pages
[   11.197152] zpool: loaded
[   11.197767] zbud: loaded
[   11.198806] VFS: Disk quotas dquot_6.5.2
[   11.199755] Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[   11.201346] msgmni has been set to 15964
[   11.202277] Key type big_key registered
[   11.207687] NET: Registered protocol family 38
[   11.208136] Key type asymmetric registered
[   11.208541] Asymmetric key parser 'x509' registered
[   11.209053] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 251)
[   11.209860] io scheduler noop registered
[   11.210716] io scheduler deadline registered (default)
[   11.211853] io scheduler cfq registered
[   11.212879] pci_hotplug: PCI Hot Plug PCI Core version: 0.5
[   11.214067] pciehp: PCI Express Hot Plug Controller Driver version: 0.4
[   11.215733] input: Power Button as /devices/LNXSYSTM:00/LNXPWRBN:00/input/input0
[   11.217284] ACPI: Power Button [PWRF]
[   11.218584] GHES: HEST is not enabled!
[   11.219541] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
[   11.244479] 00:04: ttyS0 at I/O 0x3f8 (irq = 4) is a 16550A
[   11.246402] Non-volatile memory driver v1.3
[   11.247288] Linux agpgart interface v0.103
[   11.248474] crash memory driver: version 1.1
[   11.249529] rdac: device handler registered
[   11.250590] hp_sw: device handler registered
[   11.251539] emc: device handler registered
[   11.252438] alua: device handler registered
[   11.253354] libphy: Fixed MDIO Bus: probed
[   11.254298] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[   11.255798] ehci-pci: EHCI PCI platform driver
[   11.257297] ehci-pci 0000:00:04.7: EHCI Host Controller
[   11.258488] ehci-pci 0000:00:04.7: new USB bus registered, assigned bus number 1
[   11.260438] ehci-pci 0000:00:04.7: irq 11, io mem 0xf0020000
[   11.267105] ehci-pci 0000:00:04.7: USB 2.0 started, EHCI 1.00
[   11.267859] usb usb1: New USB device found, idVendor=1d6b, idProduct=0002
[   11.268650] usb usb1: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[   11.269383] usb usb1: Product: EHCI Host Controller
[   11.269891] usb usb1: Manufacturer: Linux 3.10.0-514.el7.x86_64 ehci_hcd
[   11.270648] usb usb1: SerialNumber: 0000:00:04.7
[   11.271172] hub 1-0:1.0: USB hub found
[   11.271634] hub 1-0:1.0: 6 ports detected
[   11.272287] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[   11.272900] ohci-pci: OHCI PCI platform driver
[   11.273405] uhci_hcd: USB Universal Host Controller Interface driver
[   11.274224] uhci_hcd 0000:00:04.0: UHCI Host Controller
[   11.274837] uhci_hcd 0000:00:04.0: new USB bus registered, assigned bus number 2
[   11.275699] uhci_hcd 0000:00:04.0: detected 2 ports
[   11.276215] uhci_hcd 0000:00:04.0: irq 11, io base 0x0000c200
[   11.276882] usb usb2: New USB device found, idVendor=1d6b, idProduct=0001
[   11.277608] usb usb2: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[   11.278369] usb usb2: Product: UHCI Host Controller
[   11.278892] usb usb2: Manufacturer: Linux 3.10.0-514.el7.x86_64 uhci_hcd
[   11.279650] usb usb2: SerialNumber: 0000:00:04.0
[   11.280248] hub 2-0:1.0: USB hub found
[   11.280707] hub 2-0:1.0: 2 ports detected
[   11.281446] uhci_hcd 0000:00:04.1: UHCI Host Controller
[   11.282048] uhci_hcd 0000:00:04.1: new USB bus registered, assigned bus number 3
[   11.282825] uhci_hcd 0000:00:04.1: detected 2 ports
[   11.283401] uhci_hcd 0000:00:04.1: irq 11, io base 0x0000c220
[   11.284088] usb usb3: New USB device found, idVendor=1d6b, idProduct=0001
[   11.284835] usb usb3: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[   11.285581] usb usb3: Product: UHCI Host Controller
[   11.286124] usb usb3: Manufacturer: Linux 3.10.0-514.el7.x86_64 uhci_hcd
[   11.287106] usb usb3: SerialNumber: 0000:00:04.1
[   11.287969] hub 3-0:1.0: USB hub found
[   11.288938] hub 3-0:1.0: 2 ports detected
[   11.290276] uhci_hcd 0000:00:04.2: UHCI Host Controller
[   11.291500] uhci_hcd 0000:00:04.2: new USB bus registered, assigned bus number 4
[   11.293299] uhci_hcd 0000:00:04.2: detected 2 ports
[   11.294329] uhci_hcd 0000:00:04.2: irq 11, io base 0x0000c240
[   11.295857] usb usb4: New USB device found, idVendor=1d6b, idProduct=0001
[   11.297231] usb usb4: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[   11.298875] usb usb4: Product: UHCI Host Controller
[   11.299992] usb usb4: Manufacturer: Linux 3.10.0-514.el7.x86_64 uhci_hcd
[   11.301613] usb usb4: SerialNumber: 0000:00:04.2
[   11.302861] hub 4-0:1.0: USB hub found
[   11.303779] hub 4-0:1.0: 2 ports detected
[   11.305022] usbcore: registered new interface driver usbserial
[   11.306276] usbcore: registered new interface driver usbserial_generic
[   11.306997] usbserial: USB Serial support registered for generic
[   11.307710] i8042: PNP: PS/2 Controller [PNP0303:KBD,PNP0f13:MOU] at 0x60,0x64 irq 1,12
[   11.309565] serio: i8042 KBD port at 0x60,0x64 irq 1
[   11.310210] serio: i8042 AUX port at 0x60,0x64 irq 12
[   11.311615] mousedev: PS/2 mouse device common for all mice
[   11.314733] rtc_cmos 00:00: RTC can wake from S4
[   11.317313] rtc_cmos 00:00: rtc core: registered rtc_cmos as rtc0
[   11.319761] rtc_cmos 00:00: alarms up to one day, 114 bytes nvram
[   11.321845] cpuidle: using governor menu
[   11.323474] hidraw: raw HID events driver (C) Jiri Kosina
[   11.325584] input: AT Translated Set 2 keyboard as /devices/platform/i8042/serio0/input/input1
[   11.328917] usbcore: registered new interface driver usbhid
[   11.330889] usbhid: USB HID core driver
[   11.331498] input: VirtualPS/2 VMware VMMouse as /devices/platform/i8042/serio1/input/input2
[   11.333045] input: VirtualPS/2 VMware VMMouse as /devices/platform/i8042/serio1/input/input3
[   11.336914] drop_monitor: Initializing network drop monitor service
[   11.338590] TCP: cubic registered
[   11.339544] Initializing XFRM netlink socket
[   11.340842] NET: Registered protocol family 10
[   11.342693] NET: Registered protocol family 17
[   11.344463] microcode: CPU0 sig=0x6d3, pf=0x1, revision=0x1
[   11.346058] microcode: CPU1 sig=0x6d3, pf=0x1, revision=0x1
[   11.346720] microcode: CPU2 sig=0x6d3, pf=0x1, revision=0x1
[   11.348112] microcode: CPU3 sig=0x6d3, pf=0x1, revision=0x1
[   11.349128] microcode: Microcode Update Driver: v2.01 <tigran@aivazian.fsnet.co.uk>, Peter Oruba
[   11.351791] Loading compiled-in X.509 certificates
[   11.353139] Loaded X.509 cert 'CentOS Linux kpatch signing key: ea0413152cde1d98ebdca3fe6f0230904c9ef717'
[   11.355661] Loaded X.509 cert 'CentOS Linux Driver update signing key: 7f421ee0ab69461574bb358861dbe77762a4201b'
[   11.359456] Loaded X.509 cert 'CentOS Linux kernel signing key: d48863a7c16fcc274123e6298f74f057af19fc54'
[   11.361906] registered taskstats version 1
[   11.366920] Key type trusted registered
[   11.370855] Key type encrypted registered
[   11.375047] IMA: No TPM chip found, activating TPM-bypass!
[   11.377585] rtc_cmos 00:00: setting system clock to 2017-11-23 03:26:33 UTC (1511407593)
[   11.381816] Freeing unused kernel memory: 1680k freed
[   11.388335] systemd[1]: systemd 219 running in system mode. (+PAM +AUDIT +SELINUX +IMA -APPARMOR +SMACK +SYSVINIT +UTMP +LIBCRYPTSETUP +GCRYPT +GNUTLS +ACL +XZ -LZ4 -SECCOMP +BLKID +ELFUTILS +KMOD +IDN)
[   11.390309] systemd[1]: Detected virtualization kvm.
[   11.390877] systemd[1]: Detected architecture x86-64.
[   11.391472] systemd[1]: Running in initial RAM disk.
Welcome to CentOS Linux 7 (Core) dracut-033-463.el7 (Initramfs)!
[   11.392983] systemd[1]: No hostname configured.
[   11.394047] systemd[1]: Set hostname to <localhost>.
[   11.395244] systemd[1]: Initializing machine ID from KVM UUID.
[   11.446168] systemd[1]: Cannot add dependency job for unit blk-availability.service, ignoring: Unit not found.
[  OK  ] Reached target Swap.
[   11.449954] systemd[1]: Reached target Swap.
[   11.450385] systemd[1]: Starting Swap.
[  OK  ] Reached target Local File Systems.
[   11.451919] systemd[1]: Reached target Local File Systems.
[   11.453081] systemd[1]: Starting Local File Systems.
[  OK  ] Created slice Root Slice.
[   11.455739] systemd[1]: Created slice Root Slice.
[   11.456774] systemd[1]: Starting Root Slice.
[  OK  ] Listening on udev Kernel Socket.
[   11.459089] systemd[1]: Listening on udev Kernel Socket.
[   11.460277] systemd[1]: Starting udev Kernel Socket.
[  OK  ] Listening on udev Control Socket.
[   11.462875] systemd[1]: Listening on udev Control Socket.
[   11.464071] systemd[1]: Starting udev Control Socket.
[  OK  ] Reached target Encrypted Volumes.
[   11.466105] systemd[1]: Reached target Encrypted Volumes.
[   11.466621] systemd[1]: Starting Encrypted Volumes.
[  OK  ] Listening on Journal Socket.
[   11.468140] systemd[1]: Listening on Journal Socket.
[   11.469225] systemd[1]: Starting Journal Socket.
[  OK  ] Reached target Timers.
[   11.471121] systemd[1]: Reached target Timers.
[   11.471574] systemd[1]: Starting Timers.
[  OK  ] Created slice System Slice.
[   11.473050] systemd[1]: Created slice System Slice.
[   11.474075] systemd[1]: Starting System Slice.
[   11.476176] systemd[1]: Starting dracut cmdline hook...
         Starting dracut cmdline hook...
[   11.478308] systemd[1]: Starting Create list of required static device nodes for the current kernel...
         Starting Create list of required st... nodes for the current kernel...
[  OK  ] Reached target Slices.
[   11.480637] systemd[1]: Reached target Slices.
[   11.481585] systemd[1]: Starting Slices.
[   11.483270] systemd[1]: Starting Journal Service...
         Starting Journal Service...
[   11.485345] systemd[1]: Starting Setup Virtual Console...
         Starting Setup Virtual Console...
[   11.486880] systemd[1]: Starting Apply Kernel Variables...
         Starting Apply Kernel Variables...
[  OK  ] Started Create list of required sta...ce nodes for the current kernel.
[   11.489211] systemd[1]: Started Create list of required static device nodes for the current kernel.
[  OK  ] Started Setup Virtual Console.
[   11.492203] systemd[1]: Started Setup Virtual Console.
[  OK  ] Started Apply Kernel Variables.
[   11.494531] systemd[1]: Started Apply Kernel Variables.
[   11.496029] systemd[1]: Starting Create Static Device Nodes in /dev...
         Starting Create Static Device Nodes in /dev...
[  OK  ] Started Create Static Device Nodes in /dev.
[   11.498800] systemd[1]: Started Create Static Device Nodes in /dev.
[  OK  ] Started Journal Service.
[   11.503483] systemd[1]: Started Journal Service.
[   11.580796] BIOS EDD facility v0.16 2004-Jun-25, 1 devices found
[   11.633854] dracut-cmdline[95]: Warning: 'serial' is deprecated and has been removed.
[   11.634978] dracut-cmdline[95]: Warning: To change the console use 'console=' instead.
[  OK  ] Started dracut cmdline hook.
         Starting dracut pre-udev hook...
[   11.977878] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[   11.982984] Loading iSCSI transport class v2.0-870.
[   11.988136] iscsi: registered transport (tcp)
[   12.029864] FDC 0 is a S82078B
[   12.035982] No iBFT detected.
[   12.040791] md: raid0 personality registered for level 0
[   12.045327] md: raid1 personality registered for level 1
[   12.048389] async_tx: api initialized (async)
[   12.049907] xor: measuring software checksum speed
[   12.060024]    prefetch64-sse: 11404.000 MB/sec
[   12.070023]    generic_sse: 10684.000 MB/sec
[   12.070443] xor: using function: prefetch64-sse (11404.000 MB/sec)
[   12.091019] raid6: sse2x1   gen()  6390 MB/s
[   12.108019] raid6: sse2x2   gen()  8179 MB/s
[   12.125024] raid6: sse2x4   gen()  9402 MB/s
[   12.125417] raid6: using algorithm sse2x4 gen() (9402 MB/s)
[   12.125887] raid6: using intx1 recovery algorithm
[   12.132808] md: raid6 personality registered for level 6
[   12.133386] md: raid5 personality registered for level 5
[   12.133857] md: raid4 personality registered for level 4
[   12.137064] tsc: Refined TSC clocksource calibration: 2593.757 MHz
[   12.141584] md: raid10 personality registered for level 10
[   12.144679] md: linear personality registered for level -1
[   12.150533] device-mapper: uevent: version 1.0.3
[   12.151104] device-mapper: ioctl: 4.34.0-ioctl (2015-10-28) initialised: dm-devel@redhat.com
[   12.168057] device-mapper: multipath: version 1.11.0 loaded
[   12.171148] device-mapper: multipath round-robin: version 1.1.0 loaded
[   12.205932] RPC: Registered named UNIX socket transport module.
[   12.206577] RPC: Registered udp transport module.
[   12.206994] RPC: Registered tcp transport module.
[   12.207480] RPC: Registered tcp NFSv4.1 backchannel transport module.
[  OK  ] Started dracut pre-udev hook.
         Starting udev Kernel Device Manager...
[  OK  ] Started udev Kernel Device Manager.
         Starting dracut pre-trigger hook...
[  OK  ] Started dracut pre-trigger hook.
         Starting udev Coldplug all Devices...
         Mounting Configuration File System...
[  OK  ] Started udev Coldplug all Devices.
[  OK  ] Mounted Configuration File System.
         Starting Device-Mapper Multipath Device Controller...
         Starting Show Plymouth Boot Screen...
[  OK  ] Reached target System Initialization.
[  OK  ] Listening on Open-iSCSI iscsiuio Socket.
[  OK  ] Reached target Sockets.
[   12.596692] 8139cp: 8139cp: 10/100 PCI Ethernet driver v1.3 (Mar 22, 2004)
[   12.604714] 8139cp 0000:00:03.0 eth0: RTL-8139C+ at 0xffffc90000c0a000, 52:54:00:19:15:dc, IRQ 11
[   12.610581] 8139too: 8139too Fast Ethernet driver 0.9.28
[   12.621067] scsi host0: ata_piix
[   12.622482] scsi host1: ata_piix
[   12.622867] ata1: PATA max MWDMA2 cmd 0x1f0 ctl 0x3f6 bmdma 0xc000 irq 14
[   12.623960] ata2: PATA max MWDMA2 cmd 0x170 ctl 0x376 bmdma 0xc008 irq 15
[   12.625226] 8021q: 802.1Q VLAN Support v1.8
[   12.625820] ACPI: PCI Interrupt Link [LNKA] enabled at IRQ 10
[   12.625931] virtio-pci 0000:00:05.0: virtio_pci: leaving for legacy driver
[  OK  ] Started Device-Mapper Multipath Device Controller.
         Starting Open-iSCSI...
[  OK  ] Started Open-iSCSI.
         Starting dracut initqueue hook...
[  OK  ] Started Show Plymouth Boot Screen.
[  OK  ] Reached target Paths.
[  OK  ] Reached target Basic System.
[   12.776596] ata2.00: ATAPI: QEMU DVD-ROM, 0.12.1, max UDMA/100
[   12.777597] ata2.00: configured for MWDMA2
[   12.778763] ata1.00: ATA-7: QEMU HARDDISK, 0.12.1, max UDMA/100
[   12.780112] ata1.00: 62914560 sectors, multi 16: LBA48
[   12.782112] ata1.00: configured for MWDMA2
[   12.783303] scsi 0:0:0:0: Direct-Access     ATA      QEMU HARDDISK    .1   PQ: 0 ANSI: 5
[   12.796034] scsi 1:0:0:0: CD-ROM            QEMU     QEMU DVD-ROM     0.12 PQ: 0 ANSI: 5
[   12.813819] sr 1:0:0:0: [sr0] scsi3-mmc drive: 4x/4x xa/form2 tray
[   12.815161] cdrom: Uniform CD-ROM driver Revision: 3.20
[   12.827978] sd 0:0:0:0: [sda] 62914560 512-byte logical blocks: (32.2 GB/30.0 GiB)
[   12.828865] sd 0:0:0:0: [sda] Write Protect is off
[   12.829424] sd 0:0:0:0: [sda] Write cache: enabled, read cache: enabled, doesn't support DPO or FUA
[   12.832046] sd 0:0:0:0: [sda] Attached SCSI disk
[   13.053705] dracut-initqueue[578]: mount: /dev/sr0 is write-protected, mounting read-only
[   13.195573] loop: module loaded
[  OK  ] Started dracut initqueue hook.
[  OK  ] Reached target Remote File Systems (Pre).
[  OK  ] Reached target Remote File Systems.
         Starting dracut pre-mount hook...
[  OK  ] Started dracut pre-mount hook.
[  OK  ] Reached target Initrd Root File System.
         Starting Reload Configuration from the Real Root...
[  OK  ] Started Reload Configuration from the Real Root.
[  OK  ] Reached target Initrd File Systems.
         Starting dracut mount hook...
[   13.486991] EXT4-fs (dm-0): mounted filesystem with ordered data mode. Opts: (null)
[  OK  ] Started dracut mount hook.
[  OK  ] Reached target Initrd Default Target.
         Starting dracut pre-pivot and cleanup hook...
[  OK  ] Started dracut pre-pivot and cleanup hook.
         Starting Cleaning Up and Shutting Down Daemons...
[  OK  ] Stopped target Timers.
         Starting Plymouth switch root service...
[  OK  ] Stopped Cleaning Up and Shutting Down Daemons.
[  OK  ] Stopped dracut pre-pivot and cleanup hook.
         Stopping dracut pre-pivot and cleanup hook...
[  OK  ] Stopped target Remote File Systems.
[  OK  ] Stopped target Remote File Systems (Pre).
[  OK  ] Stopped target Initrd Default Target.
[  OK  ] Stopped dracut mount hook.
         Stopping dracut mount hook...
[  OK  ] Stopped dracut pre-mount hook.
         Stopping dracut pre-mount hook...
[  OK  ] Stopped target Basic System.
[  OK  ] Stopped target Paths.
[  OK  ] Stopped target Slices.
[  OK  ] Stopped target Sockets.
[  OK  ] Closed Open-iSCSI iscsiuio Socket.
[  OK  ] Stopped target System Initialization.
[  OK  ] Stopped target Encrypted Volumes.
[  OK  ] Stopped target Swap.
[  OK  ] Stopped target Local File Systems.
[  OK  ] Stopped Apply Kernel Variables.
         Stopping Apply Kernel Variables...
[  OK  ] Stopped dracut initqueue hook.
         Stopping dracut initqueue hook...
         Stopping Open-iSCSI...
[  OK  ] Stopped Open-iSCSI.
         Stopping Device-Mapper Multipath Device Controller...
[  OK  ] Started Plymouth switch root service.
[  OK  ] Stopped Device-Mapper Multipath Device Controller.
[  OK  ] Stopped udev Coldplug all Devices.
         Stopping udev Coldplug all Devices...
[  OK  ] Stopped dracut pre-trigger hook.
         Stopping dracut pre-trigger hook...
         Stopping udev Kernel Device Manager...
[  OK  ] Stopped udev Kernel Device Manager.
[  OK  ] Stopped Create Static Device Nodes in /dev.
         Stopping Create Static Device Nodes in /dev...
[  OK  ] Stopped Create list of required sta...ce nodes for the current kernel.
         Stopping Create list of required st... nodes for the current kernel...
[  OK  ] Stopped dracut pre-udev hook.
         Stopping dracut pre-udev hook...
[  OK  ] Stopped dracut cmdline hook.
         Stopping dracut cmdline hook...
[  OK  ] Closed udev Control Socket.
[  OK  ] Closed udev Kernel Socket.
         Starting Cleanup udevd DB...
[  OK  ] Started Cleanup udevd DB.
[  OK  ] Reached target Switch Root.
         Starting Switch Root...
[   13.885782] systemd-journald[100]: Received SIGTERM from PID 1 (systemd).
[   14.900363] type=1403 audit(1511407597.022:2): policy loaded auid=4294967295 ses=4294967295
[   14.909553] systemd[1]: Successfully loaded SELinux policy in 500.999ms.
[   15.075866] systemd[1]: Relabelled /dev and /run in 49.402ms.
Welcome to CentOS Linux 7 (Core)!
[  OK  ] Stopped Switch Root.
[  OK  ] Listening on udev Control Socket.
[  OK  ] Listening on udev Kernel Socket.
         Mounting POSIX Message Queue File System...
[  OK  ] Created slice system-anaconda\x2dtmux.slice.
[  OK  ] Reached target Timers.
[  OK  ] Listening on LVM2 poll daemon socket.
[  OK  ] Listening on Delayed Shutdown Socket.
[  OK  ] Listening on /dev/initctl Compatibility Named Pipe.
[  OK  ] Created slice User and Session Slice.
[  OK  ] Reached target Slices.
         Mounting Debug File System...
         Mounting Temporary Directory...
[  OK  ] Stopped target Switch Root.
[  OK  ] Stopped target Initrd File Systems.
[  OK  ] Listening on LVM2 metadata daemon socket.
         Mounting Huge Pages File System...
[  OK  ] Stopped target Initrd Root File System.
[  OK  ] Stopped Journal Service.
         Starting Journal Service...
         Starting Monitoring of LVM2 mirrors... dmeventd or progress polling...
         Starting Create list of required st... nodes for the current kernel...
[  OK  ] Reached target Swap.
[  OK  ] Reached target Paths.
         Starting Remount Root and Kernel File Systems...
         Starting Apply Kernel Variables...
[  OK  ] Set up automount Arbitrary Executab...ats File System Automount Point.
[  OK  ] Mounted POSIX Message Queue File System.
[  OK  ] Mounted Huge Pages File System.
[  OK  ] Mounted Debug File System.
[  OK  ] Mounted Temporary Directory.
[  OK  ] Started Create list of required sta...ce nodes for the current kernel.
[  OK  ] Started Remount Root and Kernel File Systems.
         Starting Rebuild Hardware Database...
         Starting Load/Save Random Seed...
         Starting Configure read-only root support...
         Starting Create Static Device Nodes in /dev...
[  OK  ] Started Apply Kernel Variables.
[  OK  ] Started Load/Save Random Seed.
[  OK  ] Started Journal Service.
         Starting Flush Journal to Persistent Storage...
[  OK  ] Started Configure read-only root support.
[  OK  ] Started Flush Journal to Persistent Storage.
[  OK  ] Started Create Static Device Nodes in /dev.
         Starting udev Kernel Device Manager...
[  OK  ] Started LVM2 metadata daemon.
         Starting LVM2 metadata daemon...
[  OK  ] Started udev Kernel Device Manager.
[  OK  ] Started Rebuild Hardware Database.
         Starting udev Coldplug all Devices...
[  OK  ] Started udev Coldplug all Devices.
         Starting udev Wait for Complete Device Initialization...
         Starting Device-Mapper Multipath Device Controller...
[  OK  ] Started Monitoring of LVM2 mirrors,...ng dmeventd or progress polling.
[  OK  ] Started Device-Mapper Multipath Device Controller.
[  OK  ] Reached target Local File Systems (Pre).
[  OK  ] Started udev Wait for Complete Device Initialization.
         Starting Activation of DM RAID sets...
[  OK  ] Started Activation of DM RAID sets.
[  OK  ] Reached target Local File Systems.
         Starting Rebuild Journal Catalog...
         Starting Tell Plymouth To Write Out Runtime Data...
         Starting Import network configuration from initramfs...
[  OK  ] Reached target Encrypted Volumes.
[  OK  ] Started Tell Plymouth To Write Out Runtime Data.
[  OK  ] Started Rebuild Journal Catalog.
         Starting Update is Completed...
[  OK  ] Started Update is Completed.
[  OK  ] Started Import network configuration from initramfs.
         Starting Create Volatile Files and Directories...
[  OK  ] Started Create Volatile Files and Directories.
         Starting Update UTMP about System Boot/Shutdown...
[  OK  ] Started Update UTMP about System Boot/Shutdown.
[  OK  ] Reached target System Initialization.
[  OK  ] Listening on Open-iSCSI iscsiuio Socket.
[  OK  ] Listening on Open-iSCSI iscsid Socket.
[  OK  ] Listening on D-Bus System Message Bus Socket.
[  OK  ] Reached target Sockets.
[  OK  ] Reached target Basic System.
         Starting Login Service...
         Starting Dump dmesg to /var/log/dmesg...
         Starting Terminate Plymouth Boot Screen...
[  OK  ] Started Anaconda NetworkManager configuration.
         Starting Anaconda NetworkManager configuration...
         Starting pre-anaconda logging service...
         Starting Service enabling compressing RAM with zRam...
[  OK  ] Started Hardware RNG Entropy Gatherer Daemon.
         Starting Hardware RNG Entropy Gatherer Daemon...
         Starting firewalld - dynamic firewall daemon...
         Starting Wait for Plymouth Boot Screen to Quit...
Starting installer, one moment...
anaconda 21.48.22.93-1 for CentOS Linux 7 started.
* installation log files are stored in /tmp during the installation
* shell is available on TTY2
* when reporting a bug add logs from /tmp as separate text/plain attachments
03:26:51 Not asking for VNC because we don't have a network
================================================================================
================================================================================
Installation
1) [x] Language settings                 2) [!] Time settings
        (English (United States))                (Timezone is not set.)
3) [!] Installation source               4) [!] Software selection
        (Processing...)                          (Processing...)
5) [!] Installation Destination          6) [x] Kdump
        (No disks selected)                      (Kdump is enabled)
7) [ ] Network configuration             8) [!] Root password
        (Not connected)                          (Password is not set.)
9) [!] User creation
        (No user will be created)
  Please make your choice from above ['q' to quit | 'b' to begin installation |
  'r' to refresh]:
[anaconda] 1:main* 2:shell  3:log  4:storage-lo> Switch tab: Alt+Tab | Help: F1



#连接虚拟机
virsh console rms-test






root@jump:~/.ssh# virsh --connect=qemu+ssh://root@192.168.10.234:1116/system
Welcome to virsh, the virtualization interactive terminal.
Type:  'help' for help with commands
       'quit' to quit
virsh # list
Id    Name                           State
----------------------------------------------------
virsh # list --all
Id    Name                           State
----------------------------------------------------
-     agg-web-avi                    shut off
-     api-avl                        shut off
-     desktop                        shut off
-     docker-01                      shut off
-     docker-02                      shut off
-     docker-03                      shut off
-     es-data-01-avl                 shut off
-     es-data-02-avl                 shut off
-     es-data-04-avl                 shut off
-     es-master-01-a                 shut off
-     es-master-02                   shut off
-     es-test-wj                     shut off
-     horse_test                     shut off
-     k8s-m                          shut off
-     k8s-m-o                        shut off
-     k8s-w                          shut off
-     mongo-test-01                  shut off
-     operating-6001                 shut off
-     rms-test                       shut off
-     rms-test-01                    shut off
-     rms-test-other                 shut off
-     rms01                          shut off
-     rms02                          shut off
-     rms03                          shut off
-     rmsparse                       shut off
-     web-avi-test                   shut off
-     wordpress                      shut off
virsh #







root@huzhi-dev:/srv/webvirtcloud# python
Python 2.7.12 (default, Nov 20 2017, 18:23:56)
[GCC 5.4.0 20160609] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import libvirt
>>> conn=libvirt.open("qemu+ssh://root@192.168.10.234:1116/system")
>>> names = conn.listDefinedDomains()
>>> print names
['es-data-02-avl', 'mongo-test-01', 'rms-test-other', 'es-test-wj', 'docker-01', 'desktop', 'es-master-01-a', 'k8s-w', 'rmsparse', 'es-data-04-avl', 'es-data-01-avl', 'es-master-02', 'rms-test', 'rms01', 'rms03', 'docker-02', 'k8s-m-o', 'web-avi-test', 'rms02', 'agg-web-avi', 'operating-6001', 'wordpress', 'k8s-m', 'horse_test', 'docker-03', 'api-avl', 'rms-test-01']
>>>





