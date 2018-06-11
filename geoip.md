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
