# trojan  
```
apt-get update && apt-get install curl -y&& apt-get install socat -y && curl https://get.acme.sh | sh
mkdir /etc/trojan/
~/.acme.sh/acme.sh --issue --nginx -d example.com -k ec-256 --log
~/.acme.sh/acme.sh --installcert -d example.com --fullchainpath /etc/trojan/trojan.crt --keypath /etc/trojan/trojan.key --ecc
```