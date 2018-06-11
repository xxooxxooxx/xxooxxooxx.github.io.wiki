```
C:

echo '50 lan' >> /etc/iproute2/rt_tables
ip rule add from 10.0.7.0/24 table lan
ip route add default via 10.0.7.1 dev vpn table lan

S:

systemctl enable tinc@netname
iptables -t nat -A PREROUTING -p tcp -d P_IP -m tcp --dport 28065 -j DNAT --to 10.0.7.10:28065
iptables -t nat -A POSTROUTING -m iprange --src-range 10.0.7.2-10.0.7.20 -j SNAT --to-source P_IP
```