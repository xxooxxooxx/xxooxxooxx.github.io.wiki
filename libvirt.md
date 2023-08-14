### install
```
apt -y install qemu-kvm libvirt-daemon-system virtinst libguestfs-tools bridge-utils
systemctl status libvirtd

apt install virt-manager

```
### check
```
virt-host-validate
```
### network
```
virsh net-list --all
virsh net-start default
virsh net-autostart default
```
### guest  
+ debian
```
virt-install --virt-type kvm --name buster-amd64 \
--location http://deb.debian.org/debian/dists/buster/main/installer-amd64/ \
--os-variant debian10 \
--disk size=10 --memory 1000 \
--graphics none \
--console pty,target_type=serial \
--extra-args "console=ttyS0"
```
+ openbsd
```
virt-install --virt-type kvm --name openbsd \
--cdrom=/var/lib/libvirt/boot/install70.iso \
--network=default,model=virtio \
--disk size=10 --memory 1000 \
--graphics vnc,port=6333
```
```
Connecting a physical monitor and keyboard to the board, opening a terminal and running echo $DISPLAY. (in the keyboard/monitor session, not the SSH session). Then set that on your remote session as export DISPLAY=:X (where X is what was printed before).

ssh -L 6333:127.0.0.1:6333 root@ip
```
```
virsh list --all
virsh domiflist openbsd
virsh domifaddr openbsd
```
+ Stopping and removing
```
virsh destroy openbsd
virsh undefine openbsd
```