+ Server

BIND,with Nginx as a TLS proxy

/etc/bind/named.conf.options  
```
listen-on port 8853 { 127.0.0.1; };
listen-on port 53 {  xx.xx.xx.xx; 10.0.7.1; };
listen-on-v6 { none; };
tcp-clients 1024;
allow-recursion { 127.0.0.1; 10.0.7.0/24; };
```
/etc/nginx/nginx.conf  
```
stream {
    upstream dns_tcp_servers {
        server 127.0.0.1:8853;
    }

    server {
        listen 853 ssl;
        proxy_pass dns_tcp_servers;

        ssl_certificate /etc/letsencrypt/live/xxxxxx.xxx/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/xxxxxx.xxx/privkey.pem;
        ssl_dhparam /etc/letsencrypt/live/xxxxxx.xxx/dhparam.pem;

        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers 'TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384';
        ssl_ecdh_curve secp521r1:secp384r1:prime256v1;
        ssl_prefer_server_ciphers on;
        ssl_stapling on;
        ssl_stapling_verify on;
        ssl_session_tickets   on;
        ssl_session_timeout   4h;
        ssl_handshake_timeout 30s;
    }
}
```   
+ Test Servers  
[https://getdnsapi.net/query/](https://getdnsapi.net/query/)

```
apt-get install knot-dnsutils
kdig -d @xx.xx.xx.xx +tls-ca +tls-host=xxxxxx.xxx www.google.com
```
+ Client

Unbound  
```
forward-zone:
  name: "."
  forward-addr: 1.1.1.1@853
  forward-addr: 1.0.0.1@853
  forward-addr: 2606:4700:4700::1111@853
  forward-addr: 2606:4700:4700::1001@853
  forward-ssl-upstream: yes
```

[Stubby](https://dnsprivacy.org/wiki/display/DP/DNS+Privacy+Daemon+-+Stubby#DNSPrivacyDaemon-Stubby-Configuration)

```
  - address_data: xx.xx.xx.xx
    tls_auth_name: "xxxxxx.xxx"
    tls_pubkey_pinset:
      - digest: "sha256"
        value: xfup/tOOwlzZKHLMFJYAo5nwP0SG4ARXDnfQmQwcye4=
```
```
echo | openssl s_client -connect 'xx.xx.xx.xx:853' 2>/dev/null | openssl x509 -pubkey -noout | openssl pkey -pubin -outform der | openssl dgst -sha256 -binary | openssl enc -base64
```

[https://dnsprivacy.org/](https://dnsprivacy.org/)