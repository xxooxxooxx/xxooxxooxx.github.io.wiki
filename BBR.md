执行 lsmod | grep bbr，如果结果中没有 tcp_bbr 的话就先执行
```
modprobe tcp_bbr
echo "tcp_bbr" >> /etc/modules-load.d/modules.conf
```
执行

```
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
```
保存生效

```
sysctl -p
```

执行

```
sysctl net.ipv4.tcp_available_congestion_control
sysctl net.ipv4.tcp_congestion_control
```

如果结果都有 bbr, 则证明你的内核已开启 bbr

执行 lsmod | grep bbr, 看到有 tcp_bbr 模块即说明 bbr 已启动


ulimit -n 1048576 #用户单进程的最大文件数 当前会话生效  
```
echo 'root soft nofile 1048576' >> /etc/security/limits.conf
echo 'root hard nofile 1048576' >> /etc/security/limits.conf

echo "net.ipv4.ip_local_port_range = 1024 65000" >>/etc/sysctl.conf
#echo "net.ipv4.tcp_tw_recycle = 1" >>/etc/sysctl.conf
#echo "net.ipv4.tcp_tw_reuse = 1" >>/etc/sysctl.conf
#echo "net.ipv4.tcp_syncookies = 1" >>/etc/sysctl.conf
echo "net.core.somaxconn = 2048" >>/etc/sysctl.conf

kernel.msgmnb = 65536
kernel.msgmax = 65536
net.core.wmem_max = 12582912
net.core.rmem_max = 12582912
net.ipv4.tcp_rmem = 10240 87380 12582912
net.ipv4.tcp_wmem = 10240 87380 12582912
```
#允许系统打开的端口范围。  
#启用 timewait 快速回收。  
#开启重用。允许将 TIME-WAIT sockets 重新用于新的 TCP 连接。  
#开启 SYN Cookies，当出现 SYN 等待队列溢出时，启用 cookies 来处理。  
#应用中 listen 函数的 backlog 默认会给我们内核参数的 net.core.somaxconn 限制到128(默认)  


