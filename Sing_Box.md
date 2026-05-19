```
wget https://go.dev/dl/go1.24.0.linux-amd64.tar.gz -O  - | tar -C /usr/local -xz
echo 'export GOROOT=/usr/local/go' > /etc/profile.d/golang.sh
echo 'export PATH=$PATH:/usr/local/go/bin' >> /etc/profile.d/golang.sh
source /etc/profile.d/golang.sh

go install -v -trimpath -ldflags "-s -w -buildid=" \
-tags with_quic,with_grpc,with_wireguard,with_acme,with_ech,with_gvisor,with_utls,with_reality_server \
github.com/sagernet/sing-box/cmd/sing-box@latest

cp ~/go/bin/sing-box /usr/local/bin/
chmod +x /usr/local/bin/sing-box
```
```
export VER=1.13.12
wget https://github.com/SagerNet/sing-box/releases/download/v$VER/sing-box-$VER-linux-amd64.tar.gz
mkdir /usr/local/etc/sing-box -p
tar zxvf sing-box-$VER-linux-amd64.tar.gz
mv sing-box-$VER-linux-amd64/sing-box /usr/local/bin/sing-box
chmod +x  /usr/local/bin/sing-box
```
```
tee /etc/systemd/system/sing-box.service >/dev/null <<'EOF'
[Unit]
Description=sing-box service
Wants=network-online.target nss-lookup.target
Before=nss-lookup.target

[Service]
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_BIND_SERVICE CAP_SYS_PTRACE CAP_DAC_READ_SEARCH
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_BIND_SERVICE CAP_SYS_PTRACE CAP_DAC_READ_SEARCH
ExecStart=/usr/local/bin/sing-box -D /var/lib/sing-box -C /usr/local/etc/sing-box run
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=10s
DynamicUser=yes
StateDirectory=sing-box
LimitNOFILE=infinity

[Install]
WantedBy=multi-user.target
EOF

```
```
mkdir /usr/local/etc/sing-box -p;
P1=$(sing-box generate rand 32 --base64);
P2=$(sing-box generate rand 32 --base64);
P3=$(sing-box generate rand 32 --base64);
PORT1=$(( RANDOM % 5001 + 5000 ));
TEMP_KEYS=$(sing-box generate reality-keypair);
PRIVATE_KEY=$(echo "$TEMP_KEYS" | grep "PrivateKey" | awk '{print $NF}');
PUBLIC_KEY=$(echo "$TEMP_KEYS" | grep "PublicKey" | awk '{print $NF}');
SHORT_ID=$(sing-box generate rand 8 --hex);
UUID=$(sing-box generate uuid);
PORT2=$(( RANDOM % 5001 + 5000 ));
P4=$(openssl rand -base64 12 | cut -c1-16);
P5=$(openssl rand -base64 12 | cut -c1-16);

tee /usr/local/etc/sing-box/config.json >/dev/null <<EOF
{
    "log": {
        "level": "debug",
        "disabled": true,
        "output": "box.log",
        "timestamp": true
    },
    "dns": {
        "servers": [
            {
                "type": "local",
                "tag": "local"
            }
        ]
    },
    "ntp": {
        "enabled": true,
        "server": "time.apple.com",
        "server_port": 123,
        "interval": "10m"
    },
    "endpoints": [
        {
            "type": "wireguard",
            "tag": "wg-out",
            "mtu": 1280,
            "address": [
                "172.16.0.2/32",
                "2606:4700:110:85e9:9f38:b740:9dda:51cc/128"
            ],
            "private_key": "bmXOC+F1FxEMF9dyiK2H5/1SUtzH0JuVo51h2wPfgyo=",
            "peers": [
                {
                    "address": "engage.cloudflareclient.com",
                    "port": 2408,
                    "public_key": "bmXOC+F1FxEMF9dyiK2H5/1SUtzH0JuVo51h2wPfgyo=",
                    "allowed_ips": [
                        "0.0.0.0/0",
                        "::/0"
                    ],
                    "persistent_keepalive_interval": 30,
                    "reserved": [
                        35,
                        190,
                        31
                    ]
                }
            ]
        }
    ],
    "inbounds": [
        {
            "type": "shadowtls",
            "listen": "::",
            "listen_port": $PORT1,
            "version": 3,
            "users": [
                {
                    "name": "user",
                    "password": "$P1"
                },
                {
                    "name": "utor",
                    "password": "$P2"
                }
            ],
            "handshake": {
                "server": "www.apple.com",
                "server_port": 443
            },
            "detour": "shadowsocks-in"
        },
        {
            "type": "shadowsocks",
            "tag": "shadowsocks-in",
            "listen": "127.0.0.1",
            "method": "2022-blake3-chacha20-poly1305",
            "password": "$P3",
            "multiplex": {
                "enabled": true
            }
        },
        {
            "type": "vless",
            "tag": "vless-in",
            "listen": "::",
            "listen_port": $PORT2,
            "users": [
                {
                    "name": "user2",
                    "uuid": "$UUID",
                    "flow": "xtls-rprx-vision"
                }
            ],
            "tls": {
                "enabled": true,
                "server_name": "www.apple.com",
                "reality": {
                    "enabled": true,
                    "handshake": {
                        "server": "www.apple.com",
                        "server_port": 443
                    },
                    "private_key": "$PRIVATE_KEY",
                    "short_id": [
                        "$SHORT_ID"
                    ]
                }
            },
            "multiplex": {
                "enabled": true,
                "padding": true
            }
        },
        {
            "type": "hysteria2",
            "tag": "hy2-in",
            "listen": "::",
            "listen_port": 5555,
            "up_mbps": 100,
            "down_mbps": 100,
            "ignore_client_bandwidth": true,
            "obfs": {
                "type": "salamander",
                "password": "$P4"
            },
            "users": [
                {
                    "name": "tobyxdd",
                    "password": "$P5"
                }
            ],
            "tls": {
                "enabled": true,
                "alpn": [
                    "h3"
                ],
                "certificate_path": "/etc/letsencrypt/live/example.com/fullchain.pem",
                "key_path": "/etc/letsencrypt/live/example.com/privkey.pem"
            }
        }
    ],
    "outbounds": [
        {
            "type": "direct",
            "tag": "direct"
        },
        {
            "type": "socks",
            "tag": "tor-out",
            "server": "127.0.0.1",
            "server_port": 9050,
            "version": "5"
        }
    ],
    "route": {
        "default_domain_resolver": {
            "server": "local",
            "rewrite_ttl": 60
        },
        "rules": [
            {
                "action": "sniff"
            },
            {
                "protocol": "dns",
                "action": "hijack-dns"
            },
            {
                "auth_user": [
                    "utor"
                ],
                "outbound": "tor-out"
            },
            {
                "rule_set": [
                    "openai"
                ],
                "domain_suffix": [
                    "x.com",
                    "twitter.com",
                    "t.co",
                    "twimg.com",
                    "ipx.ac",
                    "ipleak.net"
                ],
                "outbound": "wg-out"
            },
            {
                "domain_suffix": [
                    ".onion"
                ],
                "outbound": "tor-out"
            },
            {
                "rule_set": [
                    "custom"
                ],
                "outbound": "tor-out"
            }
        ],
        "rule_set": [
            {
                "type": "local",
                "tag": "custom",
                "format": "source",
                "path": "./custom.json"
            },
            {
                "type": "remote",
                "tag": "openai",
                "format": "binary",
                "url": "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-openai.srs"
            }
        ],
        "final": "direct"
    }
}
EOF

mkdir -p /var/lib/sing-box
tee /var/lib/sing-box/custom.json >/dev/null <<EOF
{
  "version": 2,
  "rules": [
    {
      "domain": [
        "ipx.ac",
        "test-ipv6.com"
      ],
      "domain_suffix": [
        "ipx.ac",
        "test-ipv6.com"
      ],
      "ip_cidr": [
        "59.153.40.0/24",
        "35.247.0.0/16"
      ]
    }
  ]
}
EOF

openssl req -x509 -newkey ed25519 -nodes -sha256 -keyout private.key -out fullchain.cer -days 3650 -subj "/CN=$(curl -4 -s ifconfig.me)"
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -sha256 -keyout private.key -out fullchain.cer -days 3650 -subj "/CN=$(curl -4 -s ifconfig.me)"
iptables -I INPUT -p udp --dport 5555 -j ACCEPT
iptables -I INPUT -p udp --dport 20000:50000 -j ACCEPT
iptables -t nat -A PREROUTING -p udp --dport 20000:50000 -j REDIRECT --to-ports 5555

/usr/local/bin/sing-box check -c /usr/local/etc/sing-box/config.json -D /var/lib/sing-box
systemctl enable --now sing-box
systemctl restart sing-box

apt install jq
cp /usr/local/etc/sing-box/config.json /usr/local/etc/sing-box/config.json.q
cat /usr/local/etc/sing-box/config.json.q | jq .>/usr/local/etc/sing-box/config.json

wireguard配置
使用Cloudflare api获得，注意现在只能注册普通账号，Zero Trust账号无法连接
https://gitlab.com/fscarmen/warp
```
+ 申请IP证书
```
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    charset utf-8;
    server_name _;
    default_type text/html;
    location ^~ /.well-known/(acme-challenge|pki-validation)/ {
        default_type text/plain;
        root /usr/share/nginx/letsencrypt;
    }
#    location / {
#        return 301 https://$host$request_uri;
#    }
    location / {
        return 418;
    }
}


server {
    listen 80 default_server;
    listen [::]:80 default_server;
    charset utf-8;
    server_name _;
    location ^~ /.well-known/(acme-challenge|pki-validation)/ {
        default_type text/plain;
        root /usr/share/nginx/letsencrypt;
    }
#    location / {
#        return 301 https://$host$request_uri;
#    }
    location / {
        return 418;
    }
}
    
curl https://get.acme.sh | sh -s email=my@example.com    
source ~/.bashrc   

acme.sh --issue --server letsencrypt -d xx.xx.xx.xx -d xxxx:xxxx:xxxx:xxxx::xxxx   -w /usr/share/nginx/letsencrypt   --certificate-profile shortlived   --days 3
    
export DEPLOY_SSH_USER="root"
export DEPLOY_SSH_CMD="ssh -p 27170"
export DEPLOY_SSH_SERVER="xx.xx.xx.xx"
export DEPLOY_SSH_KEYFILE="/opt/keys/private.key"
export DEPLOY_SSH_FULLCHAIN="/opt/keys/fullchain.cer"
export DEPLOY_SSH_REMOTE_CMD="chmod +r /opt/keys/private.key"
export DEPLOY_SSH_BACKUP=no

acme.sh --deploy -d xx.xx.xx.xx --deploy-hook ssh
acme.sh --info -d xx.xx.xx.xx
```