# Server  
[Install dnsdist](https://repo.powerdns.com/)  
[Using dnsdist for DoT and DoH](https://dnsprivacy.org/wiki/display/DP/Using+dnsdist+for+DoT+and+DoH)  
+ Confige
```
addDOHLocal("127.0.0.1:7777", "/etc/letsencrypt/live/example.com/fullchain.pem", "/etc/letsencrypt/live/example.com/privkey.pem", nil, { reusePort=true })

or
addDOHLocal("127.0.0.1:7777", nil, nil, nil, { reusePort=true, trustForwardedForHeader=true })
```
+ NGINX Reverse Proxy
```
stream {

    upstream web {
        server 127.0.0.1:443;

    }
    upstream doh {
        server 127.0.0.1:8111;
    }

    map $ssl_preread_server_name $name {
 #       doh.example.com unix:/run/nginx-doh-stream.sock;
        doh.example.com doh;
        default web;
       }

    server {
 #      listen unix:/run/nginx-doh-stream.sock  proxy_protocol;
        listen 127.0.0.1:8111 proxy_protocol;
        proxy_pass 127.0.0.1:7777;
    }

    server {
        listen 443 reuseport;
        proxy_pass $name;
        proxy_protocol on;
        ssl_preread on;
        access_log /var/log/nginx/stream_443.log stream_routing;
    }
}
```

+ NGINX Server  
```
    location = /dns-query {
        proxy_set_header X-Forwarded-For $proxy_protocol_addr;
        proxy_pass http://127.0.0.1:7777;
        if ($request_method !~ ^(GET|POST)$) {
            return 404;
        }
    }
```

+ Testing
```
apt-get purge curl
apt-get install libnghttp2-dev
wget https://github.com/curl/curl/releases/download/curl-7_73_0/curl-7.73.0.tar.gz

./configure --disable-shared --with-ca-fallback
make && make install

exec bash -l
curl -v --doh-url https://doh.example.com/dns-query https://www.google.com -o /dev/null
```
or  
[https://github.com/curl/doh](https://github.com/curl/doh)
# Client  
[Firefox DNS-over-HTTPS](https://support.mozilla.org/en-US/kb/firefox-dns-over-https)  
## cloudflared  
[cloudflared](https://developers.cloudflare.com/1.1.1.1/encryption/dns-over-https/dns-over-https-client/)  
[wiki.arch](https://wiki.archlinux.org/title/Cloudflared)
```
curl -L https://pkg.cloudflare.com/cloudflare-main.gpg | tee /usr/share/keyrings/cloudflare-archive-keyring.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/cloudflare-archive-keyring.gpg] https://pkg.cloudflare.com/cloudflared $(lsb_release -cs) main" | tee  /etc/apt/sources.list.d/cloudflared.list

apt update &&apt install cloudflared

mkdir -p /usr/local/etc/cloudflared

tee /etc/systemd/system/cloudflared-proxy-dns.service >/dev/null <<EOF
[Unit]
Description=DNS over HTTPS (DoH) proxy client
Wants=network-online.target nss-lookup.target
Before=nss-lookup.target

[Service]
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
DynamicUser=yes
ExecStart=/usr/local/bin/cloudflared --config /usr/local/etc/cloudflared/config.yml

[Install]
WantedBy=multi-user.target
EOF

tee /usr/local/etc/cloudflared/config.yml >/dev/null <<EOF
proxy-dns: true
proxy-dns-address: 127.0.0.1
proxy-dns-port: 5553
proxy-dns-bootstrap:
 - 8.8.8.8
 - 8.8.4.4
 - 9.9.9.9
 - 1.1.1.1
proxy-dns-upstream:
 - https://1.1.1.1/dns-query
 - https://doh.opendns.com/dns-query
 - https://chewbacca.meganerd.nl/dns-query
 - https://public.dns.iij.jp/dns-query
 - https://dns.rubyfish.cn/dns-query
 - https://doh.ibr.cs.tu-bs.de/dns-query
EOF

systemctl enable --now cloudflared-proxy-dns
systemctl restart cloudflared-proxy-dns
systemctl status cloudflared-proxy-dns

dig +short @127.0.0.1 -p5553 twitter.com A
```
