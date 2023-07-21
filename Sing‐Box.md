# Install
```
wget https://go.dev/dl/go1.20.6.linux-amd64.tar.gz
tar -C /usr/local -xzf go1.20.6.linux-amd64.tar.gz
echo 'export GOROOT=/usr/local/go' > /etc/profile.d/golang.sh
echo 'export PATH=$PATH:/usr/local/go/bin' >> /etc/profile.d/golang.sh
source /etc/profile.d/golang.sh

git clone -b main https://github.com/SagerNet/sing-box
cd sing-box
```
```
vi release/config/sing-box@.service
DynamicUser=yes
```

```
vi release/local/install.sh
go install -v -trimpath -ldflags "-s -w -buildid=" -tags with_quic,with_wireguard,with_acme,with_ech,with_gvisor,with_utls ./cmd/sing-box

```

```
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
```