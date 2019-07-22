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

### Remove Notice ###

* 5.1 
```
sed -i.bak "s/data.status !== 'Active'/false/g" /usr/share/pve-manager/js/pvemanagerlib.js && systemctl restart pveproxy.service
```

* 5.3 5.4 6.0  
```
sed -i.bak "s/data.status !== 'Active'/false/g" /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js && systemctl restart pveproxy.service
```

### Physical_disk_to_kvm ###

[Physical disk to kvm](https://pve.proxmox.com/wiki/Physical_disk_to_kvm)

### Proxmox/KVM GPU Passthrough ###

* /etc/default/grub (AMD amd_iommu=on or amd_iommu=pt)
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet"
```
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=pt video=efifb:off"
or
GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on video=efifb:off"
```
```
update-grub
```

* /etc/modules 
```
echo vfio >> /etc/modules
echo vfio_iommu_type1 >> /etc/modules
echo vfio_pci >> /etc/modules
echo vfio_virqfd >> /etc/modules
```
```
lspci |grep VGA
00:02.0 VGA compatible controller: Intel Corporation Device 3e91
```

```
lspci -nks 00:02.0
00:02.0 0300: 8086:3e91
        Subsystem: 1849:3e91
        Kernel driver in use: vfio-pci
        Kernel modules: i915
```

* /etc/modprobe.d/blacklist.conf 
```
echo "blacklist i915" >> /etc/modprobe.d/blacklist.conf
```

```
update-initramfs -u
```

* /etc/modprobe.d/vfio.conf 
```
echo "options vfio-pci ids=8086:3e91 disable_vga=1" > /etc/modprobe.d/vfio.conf
```

* /etc/pve/qemu-server/104.conf 
```
echo machine: q35 >> /etc/pve/qemu-server/104.conf
echo hostpci0: 00:02,x-vga=1,pcie=1 >> /etc/pve/qemu-server/104.conf
```
### clone  ###
* source
```
lvs --units b | grep vm-110
vm-110-disk-0         pve Vwi-aotz-- 214748364800B data                       50.26 
```
* destination
```
lvcreate -V 214748364800b -T pve/data -n vm-110-disk-0
```
* source
```
scp /etc/pve/qemu-server/110.conf root@192.168.0.222:/etc/pve/qemu-server/
dd if=/dev/pve/vm-110-disk-0 |ssh 192.168.0.222 -p 22 dd of=/dev/pve/vm-110-disk-0
```