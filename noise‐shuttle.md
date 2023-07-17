## noise-shuttle

```
curl -L https://github.com/Gowee/noisy-shuttle/releases/download/v0.2.1/noisy-shuttle-x86_64-unknown-linux-gnu -o /usr/local/bin/noisy-shuttle
chmod +x /usr/local/bin/noisy-shuttle

tee /etc/systemd/system/noisy-shuttle.service >/dev/null <<EOF
[Unit]
Description=noisy-shuttle - An proxy tool helps you bypass GFW
Wants=network-online.target nss-lookup.target
Before=nss-lookup.target

[Service]
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
DynamicUser=yes
ExecStart=/usr/local/bin/noisy-shuttle server 0.0.0.0:88 www.cloudflare.com:443 password -q

[Install]
WantedBy=multi-user.target
EOF

tee /etc/systemd/system/noisy-shuttle.service >/dev/null <<EOF
[Unit]
Description=noisy-shuttle - An proxy tool helps you bypass GFW
Wants=network-online.target nss-lookup.target
Before=nss-lookup.target

[Service]
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
DynamicUser=yes
ExecStart=/usr/local/bin/noisy-shuttle client 0.0.0.0:1999 IP:88 www.cloudflare.com passwd --tls-ja3 769,2570-4865-4866-4867-49195-49199-49196-49200-52393-52392-49171-49172-156-157-47-53,2570-0-23-65281-10-11-35-16-5-13-18-51-45-43-27-17513-2570-21,2570-29-23-24,0 --tls-alpn h2,http/1.1 --tls-sigalgos 1027,2052,1025,1283,2053,1281,2054,1537 --tls-versions 2570,772,771 -q

[Install]
WantedBy=multi-user.target
EOF

systemctl enable --now noisy-shuttle

```