+ ubuntu 20.04
```
sudo add-apt-repository ppa:gns3/ppa
sudo apt update
sudo apt install gns3-server gns3-gui

curl -sSLf https://get.docker.com | sudo sh
sudo apt install -qy python3 python3-pip
sudo pip3 install docker-compose

for i in ubridge libvirt kvm wireshark docker; do
  sudo usermod -aG $i $(whoami)
done
```
+ IOU Support
```
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install gns3-iou
```