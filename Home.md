**实现原理：**

配置环境为OpenWrt正能量域名使用IPS提供的DNS服务器，其它使用ss-tunnel。  
修改/etc/init.d/shadowsocks为如下
````
#!/bin/sh /etc/rc.common
# Copyright (C) 2006-2011 OpenWrt.org

START=95

SERVICE_USE_PID=1
SERVICE_WRITE_PID=1
SERVICE_DAEMONIZE=1

start() {
    service_start /usr/bin/ss-local -b 192.168.0.1 -c /etc/shadowsocks.json -u --fast-open
    service_start /usr/bin/ss-tunnel -c /etc/shadowsocks.json -l 5353 -L 8.8.4.4:53 -u
}

stop() {
    service_stop /usr/bin/ss-local
    service_stop /usr/bin/ss-tunnel
}
````
其中5353为DNS