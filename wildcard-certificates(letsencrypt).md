certbot

```
wget https://dl.eff.org/certbot-auto
chmod a+x certbot-auto
./certbot-auto --server https://acme-v02.api.letsencrypt.org/directory -d *.example.com -d example.com --manual --preferred-challenges dns-01 certonly --rsa-key-size 4096
```
dns

```
vi /etc/bind/db.example.com
_acme-challenge.example.com. IN  TXT xxxxxxxxxx7b__gtM2ARPcUTzuRj8bAGI0GLoTq_XpU
_acme-challenge.example.com. IN  TXT xxxxxxxxxxLd_Np9OiEbaE0bluedtio_1LaG0ZrQM8E

systemctl reload bind9
```
test

```
dig  -t txt _acme-challenge.example.com @8.8.8.8
```

