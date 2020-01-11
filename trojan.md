# nginx  
+ /etc/nginx/conf.d/example.com.conf  
```
server {
    listen 127.0.0.1:80;
    server_name example.com;
    location / {
        proxy_pass https://www.example.org;
        }
    add_header Strict-Transport-Security "max-age=15768000; includeSubDomains; preload;";
}

server {
    listen 80;
    listen [::]:80;
    charset utf-8;
    server_name example.com;
    location ^~ /.well-known/acme-challenge {
        default_type text/plain;
        root /var/www/html;
    }
    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 80 default;
    listen 127.0.0.1:80 default;
    listen [::]:80 default;
    server_name _;
    return 403;
}
```
# trojan  
+ [https://github.com/trojan-gfw/trojan-docker](https://github.com/trojan-gfw/trojan-docker)  
+ [https://github.com/trojan-gfw/trojan/tree/master/examples](https://github.com/trojan-gfw/trojan/tree/master/examples)  
+ [https://github.com/Neilpang/acme.sh/wiki/How-to-issue-a-cert](https://github.com/Neilpang/acme.sh/wiki/How-to-issue-a-cert)
```
apt-get update && apt-get install curl socat -y&& curl https://get.acme.sh | sh
exec bash -l
acme.sh  --upgrade  --auto-upgrade
mkdir /etc/trojan/
acme.sh --issue -w /var/www/html -d example.com -k ec-256 --log --renew-hook "killall -s 10 trojan"
acme.sh --installcert -d example.com --fullchainpath /etc/trojan/trojan.crt --keypath /etc/trojan/trojan.key --ecc --reloadcmd “systemctl enable trojan.service && systemctl restart trojan.service"
```