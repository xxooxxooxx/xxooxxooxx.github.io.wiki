+ Debian
```
apt-get update 
apt-get install iptables-dev xtables-addons-common libtext-csv-xs-perl pkg-config 
```
+ CentOS, RHEL, Fedora
```
yum update 
yum install gcc-c++ make automake kernel-devel-`uname -r` wget unzip iptables-devel perl-Text-CSV_XS 
```
+ Installing Xtables-addons  

[official xtables-addons project site](https://sourceforge.net/projects/xtables-addons/files/) 
```
wget http://downloads.sourceforge.net/project/xtables-addons/Xtables-addons/xtables-addons-2.14.tar.xz
tar xf xtables-addons-2.14.tar.xz
cd xtables-addons-2.14
./configure
make
make install
```
+ Install GeoIP Database
```
cd geoip
./xt_geoip_dl
./xt_geoip_build GeoIPCountryWhois.csv
mkdir -p /usr/share/xt_geoip/
cp -r {BE,LE} /usr/share/xt_geoip/
```
+ Using

[two-letter ISO3166 code ](https://en.wikipedia.org/wiki/ISO_3166-1)
```
iptables -m geoip --src-cc country[,country...] --dst-cc country[,country...]

iptables -I INPUT -m geoip --src-cc CN,RU -j DROP
iptables -I INPUT -m geoip ! --src-cc US -j DROP
iptables -A OUTPUT -m geoip --dst-cc IN -j DROP
```
+ Allow SeLinux from loading modules (RedHat based System)
```
chcon -vR --user=system_u /lib/modules/$(uname -r)/extra/*.ko
chcon -vR --type=lib_t /lib64/xtables/*.so
```
