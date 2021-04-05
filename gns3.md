+ ubuntu 20.04
```
add-apt-repository ppa:gns3/ppa
apt update
apt install gns3-server gns3-gui
apt install konsole

#IOU Support
dpkg --add-architecture i386
apt update
apt install gns3-iou

curl -sSLf https://get.docker.com | sh
apt install -qy python3 python3-pip
pip3 install docker-compose
```
```
for i in ubridge libvirt kvm wireshark docker; do
  sudo usermod -aG $i $(whoami)
done
```

