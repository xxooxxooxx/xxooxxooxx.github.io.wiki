+ Debian
```
apt-get update 
apt-get install linux-headers-`uname -r` iptables-dev xtables-addons-common libtext-csv-xs-perl pkg-config libnetaddr-ip-perl 

#debian 10

apt update
apt install iptables-dev dkms pkg-config git libtext-csv-xs-perl libnetaddr-ip-perl
wget http://ftp.us.debian.org/debian/pool/main/x/xtables-addons/xtables-addons-common_3.9-1_amd64.deb
wget http://ftp.us.debian.org/debian/pool/main/x/xtables-addons/xtables-addons-dkms_3.9-1_all.deb
dpkg -i *.deb
```
+ CentOS, RHEL, Fedora
```
yum update
yum -y install epel-release (reboot)  
yum install xz gcc-c++ make automake kernel-devel-`uname -r` wget unzip iptables-devel perl-Text-CSV_XS elfutils-libelf-devel
```
+ Installing Xtables-addons  

[official xtables-addons project site](https://sourceforge.net/projects/xtables-addons/files/)  
\>=4.15 3.x  
\>=3.7 2.14  
\>=2.6.32 1.47.1  
```
wget http://downloads.sourceforge.net/project/xtables-addons/Xtables-addons/xtables-addons-2.14.tar.xz
tar xf xtables-addons-2.14.tar.xz
cd xtables-addons-2.14
./configure
make
make install

dkms status
```
+ Install GeoIP Database  
Only Debian&xtables-addons-2.14  
~~cd geoip~~  
~~./xt_geoip_dl~~  
~~./xt_geoip_build GeoIPCountryWhois.csv~~  
~~mkdir -p /usr/share/xt_geoip/~~  
~~cp -r {BE,LE} /usr/share/xt_geoip/~~  

2.14
```
cd xtables-addons-2.14
git clone https://github.com/mschmitt/GeoLite2xtables
cd GeoLite2xtables
./00_download_geolite2
./10_download_countryinfo
cat /tmp/GeoLite2-Country-Blocks-IPv{4,6}.csv |
	./20_convert_geolite2 /tmp/CountryInfo.txt > /usr/share/xt_geoip/GeoIP-legacy.csv
cd ..
./xt_geoip_build -D /usr/share/xt_geoip /usr/share/xt_geoip/GeoIP-legacy.csv
```

```
git clone https://github.com/xxooxxooxx/ip /usr/share/xt_geoip
```

3.x  
```
mkdir -p /usr/share/xt_geoip
cd xtables-addons-3.5
cd geoip
./xt_geoip_dl
cd GeoLite2-Country-CSV_xxxxxxxx
../xt_geoip_build -D /usr/share/xt_geoip *.csv
```
3.8>
```
cd xtables-addons-3.8
cd geoip
wget -O dbip-country-lite.csv.gz "https://download.db-ip.com/free/dbip-country-lite-$(date +'%Y-%m').csv.gz"
gunzip dbip-country-lite.csv.gz
./xt_geoip_build -D /usr/share/xt_geoip *.csv
```

+ Using

[two-letter ISO3166 code ](https://en.wikipedia.org/wiki/ISO_3166-1)
```
iptables -m geoip --src-cc country[,country...] --dst-cc country[,country...]

iptables -I INPUT -m geoip --src-cc CN,RU -j DROP
iptables -I INPUT -m geoip ! --src-cc US -j DROP
iptables -A OUTPUT -m geoip --dst-cc IN -j DROP

cat /proc/net/ip_tables_matches
iptables -nvL

```
+ Allow SeLinux from loading modules (RedHat based System)
```
chcon -vR --user=system_u /lib/modules/$(uname -r)/extra/*.ko
chcon -vR --type=lib_t /lib64/xtables/*.so
```
+ Error

xtables-addons-1.47.1/extensions/compat_xtables.c: In function 'xtnu_ipv6_find_hdr':
```
624             //return ipv6_skip_exthdr(skb, start, nexthdrp);
                return ipv6_skip_exthdr_fragoff(skb, start, nexthdrp, fragoffp);

633             //return ipv6_find_hdr(skb, offset, target, fragoff);
                return ipv6_find_hdr(skb, offset, target, fragoff, fragflg);
```

xtables-addons-2.14/extensions/xt_TARPIT.c:295:3: error: too few arguments to function ‘NF_HOOK’  
   skb_dst(nskb)->dev, dst_output);  

xtables-addons-2.14/extensions/xt_TARPIT.c:418:10: error: too few arguments to function ‘NF_HOOK’  
          skb_dst(nskb)->dev, dst_output);  
```
294		//NF_HOOK(NFPROTO_IPV4, NF_INET_LOCAL_OUT, nskb, NULL,
		//skb_dst(nskb)->dev, dst_output);
		NF_HOOK(NFPROTO_IPV4, NF_INET_LOCAL_OUT, nskb->sk, nskb, NULL,
		skb_dst(nskb)->dev, dst_output_sk);

419		//NF_HOOK(NFPROTO_IPV6, NF_INET_LOCAL_OUT, nskb, NULL,
		//skb_dst(nskb)->dev, dst_output);
		NF_HOOK(NFPROTO_IPV6, NF_INET_LOCAL_OUT, nskb->sk, nskb, NULL,
		skb_dst(nskb)->dev, dst_output_sk);
```
Can't locate Net/CIDR/Lite.pm in @INC (you may need to install the Net::CIDR::Lite module) (@INC contains                                        : /etc/perl /usr/local/lib/x86_64-linux-gnu/perl/5.24.1 /usr/local/share/perl/5.24.1 /usr/lib/x86_64-linu                                        x-gnu/perl5/5.24 /usr/share/perl5 /usr/lib/x86_64-linux-gnu/perl/5.24 /usr/share/perl/5.24 /usr/local/lib                                        /site_perl /usr/lib/x86_64-linux-gnu/perl-base) at ./xt_geoip_build line 8.
BEGIN failed--compilation aborted at ./xt_geoip_build line 8.

apt-get install libnet-cidr-lite-perl
