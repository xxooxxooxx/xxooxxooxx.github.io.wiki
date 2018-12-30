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
```
parted /dev/sdX
unit s 
print free
resizepart 2 End
quit
e2fsck -f /dev/sdXX
resize2fs /dev/sdXX
```