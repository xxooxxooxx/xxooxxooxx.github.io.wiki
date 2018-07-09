apt-get install libcap2-bin  
vi /lib/systemd/system/shadowsocks.service

```
[Unit]
Description=Shadowsocks Daemon
After=syslog.target network.target
Wants=network.target

[Service]
User=nobody
Group=nogroup
Type=simple
ExecStartPre=+/sbin/setcap CAP_NET_BIND_SERVICE=+eip /usr/local/bin/ss-server
ExecStart=/usr/local/bin/ss-server -c /etc/shadowsocks/config.json -u --fast-open
ExecStopPost=+/sbin/setcap -r /usr/local/bin/ss-server
Restart=on-failure

[Install]
WantedBy=multi-user.target

```

systemctl daemon-reload  
systemctl enable shadowsocks  
systemctl start shadowsocks  
systemctl status shadowsocks  