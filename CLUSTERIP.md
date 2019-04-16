### vultr vps  
Private Networks 10.1.96.0/20  
cluster_ip 10.1.96.222  

server1 10.1.96.100  
server2 10.1.96.200  
test 10.1.96.33  

### server1  
/etc/network/interfaces  
```
auto ens7
iface ens7 inet static
    address 10.1.96.100
    netmask 255.255.240.0
    mtu 1450
    up ip addr add 10.1.96.222/20 dev ens7
    down ip addr del 10.1.96.222/20 dev ens7
```
```
iptables -A INPUT -i ens7 -d 10.1.96.222 -j CLUSTERIP --new --hashmode sourceip --clustermac 01:00:5e:00:00:20 --total-nodes 2 --local-node 1
echo -e '50\tlan' >> /etc/iproute2/rt_tables
ip rule add from 10.1.96.0/20 table lan
ip route add default via 10.1.96.33 dev ens7 table lan
```
### server2  
/etc/network/interfaces  
```
auto ens7
iface ens7 inet static
    address 10.1.96.200
    netmask 255.255.240.0
    mtu 1450
    up ip addr add 10.1.96.222/20 dev ens7
    down ip addr del 10.1.96.222/20 dev ens7
```
```
iptables -A INPUT -i ens7 -d 10.1.96.222 -j CLUSTERIP --new --hashmode sourceip --clustermac 01:00:5e:00:00:20 --total-nodes 2 --local-node 2
echo -e '50\tlan' >> /etc/iproute2/rt_tables
ip rule add from 10.1.96.0/20 table lan
ip route add default via 10.1.96.33 dev ens7 table lan
```

### test  
/etc/network/interfaces  
```
iface ens7 inet static
    address 10.1.96.33
    netmask 255.255.240.0
    mtu 1450
```
```
sysctl -w net.ipv4.ip_forward=1
iptables -t nat -A PREROUTING -p tcp -d test_IP -m tcp --dport 6666 -j DNAT --to-destination 10.1.96.222:22
```
```
ssh test_IP -p 6666
echo -1 > /proc/net/ipt_CLUSTERIP/10.1.96.222 # server1
echo +1 > /proc/net/ipt_CLUSTERIP/10.1.96.222 # server2
ssh test_IP -p 6666
```
[ClusterIP and Virtualization](https://pve.proxmox.com/wiki/Multicast_notes)  
[strongswan HA](https://wiki.strongswan.org/projects/strongswan/wiki/HighAvailability)