### OpenWrt x86 ###

* 转换磁盘  
[https://downloads.openwrt.org/releases/](https://downloads.openwrt.org/releases/)

```
qemu-img convert -f raw -O qcow2 openwrt-18.06.1-x86-64-combined-ext4.img vm-102-disk-1.qcow2
qemu-img check vm-102-disk-1.qcow2
qm importdisk 102 vm-102-disk-1.qcow2 local-lvm
```

* 扩展磁盘  
[http://www.system-rescue-cd.org/Download/](http://www.system-rescue-cd.org/Download/)  
编辑磁盘为需要的大小  
使用iso启动OpenWrt VM    
fdisk /dev/sda  记录sda2中start信息  
删除/dev/sda2 分区，并重新建立，start输入上一步记录的
```
fsck -f /dev/sda2
resize2fs /dev/sda2
fsck -f /dev/sda2
```