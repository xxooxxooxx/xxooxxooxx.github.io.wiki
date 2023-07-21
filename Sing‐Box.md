# Install
```
wget https://go.dev/dl/go1.20.6.linux-amd64.tar.gz
tar -C /usr/local -xzf go1.20.6.linux-amd64.tar.gz
echo 'export GOROOT=/usr/local/go' > /etc/profile.d/golang.sh
echo 'export PATH=$PATH:/usr/local/go/bin' >> /etc/profile.d/golang.sh
source /etc/profile.d/golang.sh

go install -v -trimpath -ldflags "-s -w -buildid=" \
-tags with_quic,with_wireguard,with_acme,with_ech,with_gvisor,with_utls \
github.com/sagernet/sing-box/cmd/sing-box@latest

cp ~/go/bin/sing-box /usr/local/bin/
```
```
tee /etc/systemd/system/sing-box.service >/dev/null <<EOF
[Unit]
Description=sing-box service
Documentation=https://sing-box.sagernet.org
After=network.target nss-lookup.target

[Service]
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_BIND_SERVICE CAP_SYS_PTRACE CAP_DAC_READ_SEARCH
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_BIND_SERVICE CAP_SYS_PTRACE CAP_DAC_READ_SEARCH
ExecStart=/usr/local/bin/sing-box -D /var/lib/sing-box -C /usr/local/etc/sing-box run
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
DynamicUser=yes
RestartSec=10s
LimitNOFILE=infinity

[Install]
WantedBy=multi-user.target
EOF

```

```
mkdir /usr/local/etc/sing-box -p
export P1=`openssl rand -base64 32`
export P2=`openssl rand -base64 32`

tee /usr/local/etc/sing-box/config.json >/dev/null <<EOF
{
        "log": {
                "level": "trace"
        },
        "inbounds": [{
                "type": "shadowtls",
                "listen": "::",
                "listen_port": 4443,
                "version": 2,
                "password": "$P1",
                "handshake": {
                        "server": "www.apple.com",
                        "server_port": 443
                },
                "detour": "shadowsocks-in"
        }, {
                "type": "shadowsocks",
                "tag": "shadowsocks-in",
                "listen": "127.0.0.1",
                "method": "2022-blake3-chacha20-poly1305",
                "password": "$P2"
        }],
        "outbounds": [{
                "type": "direct",
                "tag": "direct"
        }]
}
EOF

systemctl enable --now sing-box
```