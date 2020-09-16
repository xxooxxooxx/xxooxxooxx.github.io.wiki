```
dnssec-keygen -a HMAC-SHA512 -b 512 -n HOST -r /dev/urandom tsigkey

cat Ktsigkey.+165+04436.key
tsigkey. IN KEY 512 3 165 xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx==
```

vi /etc/bind/named.conf.tsigkeys  
```
key "master-slave" {
 algorithm HMAC-SHA512;
 secret "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx==";
};
```

master:   
vi /etc/bind/named.conf  
```
include "/etc/bind/named.conf.tsigkeys";
.
.
.
zone "xxxxxx.xxx" IN {
     type master;
     file "/etc/bind/db.xxxxxx.xxx";
     allow-transfer { key master-slave; };
     allow-update { none; };
 };
.
.
.
```
slave:  
vi /etc/bind/named.conf  
```
include "/etc/bind/named.conf.tsigkeys";
.
.
.
zone "xxxxxx.xxx" IN {
     type slave;
     file "/etc/bind/slave/db.xxxxxx.xxx";
     masters { <master_ipaddr>; };
     masterfile-format text;
     allow-transfer { none; };
#     allow-update { none; };
 };
server <master_ipaddr> {
     keys { master-slave; };
 };
.
.
.
```
Testing:  
```
dig @<master_ipaddr> xxxxxx.xxx axfr
dig @<master_ipaddr> xxxxxx.xxx axfr -k /etc/bind/named.conf.tsigkeys
```