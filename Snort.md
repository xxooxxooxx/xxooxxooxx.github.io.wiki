### installing ###

Debian 8+

```
apt-get install ethtool build-essential libpcap-dev libpcre3-dev libdumbnet-dev bison flex zlib1g-dev liblzma-dev openssl libssl-dev libnetfilter-queue-dev

vi /etc/network/interfaces

post-up ethtool -K eth0 gro off
post-up ethtool -K eth0 lro off

mkdir ~/snort_src && cd ~/snort_src

wget https://www.snort.org/downloads/snort/daq-2.0.6.tar.gz
tar -xvzf daq-2.0.6.tar.gz
cd daq-2.0.6

./configure
make
make install


cd ~/snort_src
wget https://www.snort.org/downloads/snort/snort-2.9.11.1.tar.gz
tar -xvzf snort-2.9.11.1.tar.gz
cd snort-2.9.11.1
./configure --enable-sourcefire
make
sudo make install

ldconfig

ln -s /usr/local/bin/snort /usr/sbin/snort

snort -V
snort --daq-list

groupadd snort
useradd snort -r -s /sbin/nologin -c SNORT_IDS -g snort


mkdir /etc/snort
mkdir /etc/snort/rules
mkdir /etc/snort/rules/iplists
mkdir /etc/snort/preproc_rules
mkdir /usr/local/lib/snort_dynamicrules
mkdir /etc/snort/so_rules
touch /etc/snort/rules/iplists/black_list.rules
touch /etc/snort/rules/iplists/white_list.rules
touch /etc/snort/rules/local.rules
touch /etc/snort/sid-msg.map
mkdir /var/log/snort
mkdir /var/log/snort/archived_logs
chmod -R 5775 /etc/snort
chmod -R 5775 /var/log/snort
chmod -R 5775 /var/log/snort/archived_logs
chmod -R 5775 /etc/snort/so_rules
chmod -R 5775 /usr/local/lib/snort_dynamicrules
chown -R snort:snort /etc/snort
chown -R snort:snort /var/log/snort
chown -R snort:snort /usr/local/lib/snort_dynamicrules


cd ~/snort_src/snort-2.9.11.1/etc
cp *.conf* /etc/snort
cp *.map /etc/snort
cp *.dtd /etc/snort

cd  ~/snort_src/snort-2.9.11.1/src/dynamic-preprocessors/build/usr/local/lib/snort_dynamicpreprocessor/
cp * /usr/local/lib/snort_dynamicpreprocessor/

sed -i 's/include \$RULE\_PATH/#include \$RULE\_PATH/' /etc/snort/snort.conf

vi /etc/snort/snort.conf


var RULE_PATH /etc/snort/rules                      # line 104
var SO_RULE_PATH /etc/snort/so_rules                # line 105
var PREPROC_RULE_PATH /etc/snort/preproc_rules      # line 106
 
var WHITE_LIST_PATH /etc/snort/rules/iplists        # line 113
var BLACK_LIST_PATH /etc/snort/rules/iplists        # line 114


include $RULE_PATH/local.rules

//测试内模式
snort -A console -Q --daq nfq --daq-mode inline --daq-var device=eth0 --daq-var queue=4 -c /etc/snort/snort.conf  


//也可以写到配置文件中（不推荐)
config daq: nfq
config daq_mode: inline
config daq_var: queue=4

/etc/snort/rules/local.rules

drop icmp any any -> $HOME_NET any (msg:"ICMP test detected"; GID:1; sid:10000001; rev:001; classtype:icmp-event;)

iptables -I INPUT -p icmp -j NFQUEUE --queue-num=4 --queue-bypass


wget https://www.snort.org/rules/community -O ~/community.tar.gz
tar -xvf ~/community.tar.gz -C ~/
cp ~/community-rules/* /etc/snort/rules


https://www.upcloud.com/support/installing-snort-on-debian/
http://sublimerobots.com/2017/06/snort-ips-with-nfq-routing-on-ubuntu/

classtype: network-scan;

端口扫描

snort -A fast  -u snort -g snort -c /etc/snort/snort.conf

vi /etc/snort/snrot.conf

include $PREPROC_RULE_PATH/preprocessor.rules
preprocessor sfportscan: proto  { all } memcap { 10000000 } sense_level { low } logfile { scan.log }

http://manual-snort-org.s3-website-us-east-1.amazonaws.com/node18.html

vi /etc/snort/preproc_rules/preprocessor.rules

alert ( msg: "Portscan"; sid: 11000000; gid: 122; rev: 1; classtype: network-scan;)


apt-get install libperl4-corelibs-perl

wget http://www.chaotic.org/guardian/guardian-1.7.tar.gz
tar zxvf guardian-1.7.tar.gz
cd guardian-1.7

cp guardian.pl /usr/local/bin/
cp scripts/iptables_block.sh /usr/local/bin/guardian_block.sh
cp scripts/iptables_unblock.sh /usr/local/bin/guardian_unblock.sh
cp guardian.conf /etc/snort/
touch /etc/snort/guardian.ignore
touch /etc/snort/guardian.target
touch /var/log/snort/guardian.log


vi /usr/local/bin/guardian.pl
87   #if (/(\d+\.\d+\.\d+\.\d+):\d+ -\> (\d+\.\d+\.\d+\.\d+):\d+/) {
     if (/(\d+\.\d+\.\d+\.\d+)(?::\d+)? -\> (\d+\.\d+\.\d+\.\d+)(?::\d+)?/) {


vi /etc/snort/guardian.conf

# The machines IP address that is visable to the internet
# If this is left undefined, then guardian will attempt to get the information
# from ifconfig, as long as it has an interface to use. This would be useful
# for people on ppp links, or dhcp machines, or if you are lazy :)
HostIpAddr     xx.xx.xx.xx

# Here we define the interface which we will use to guess the IP address, and
# block incoming offending packets. This is the only option that is required
# for guardian to run. If the rest are undefined, guardian will use the default.
Interface       eth0

# The last octet of the ip address, which gives us the gateway address.
HostGatewayByte  1

# Guardian's log file
LogFile         /var/log/snort/guardian.log

# Snort's alert file. This can be the snort.alert file, or a syslog file
# There might be some snort alerts that get logged to syslog which guardian
# might not see..
AlertFile       /var/log/snort/alert

# The list of ip addresses to ignore
IgnoreFile      /etc/snort/guardian.ignore

# This is a list of IP addresses on the current host, in case there is more
# than one. If this file doesn't exist, then it will assume you want to run
# with the default setup (machine's ip address, and broadcast/network).
TargetFile      /etc/snort/guardian.target

# The time in seconds to keep a host blocked. If undefined, it defaults to
# 99999999, which basicly disables the feature.
TimeLimit       99999999

/usr/local/bin/guardian.pl -c /etc/snort/guardian.conf


service 

vi /lib/systemd/system/snort.service


[Unit]
Description=Snort NIDS Daemon
After=syslog.target network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/snort -q -u snort -g snort -c /etc/snort/snort.conf -i eth0

[Install]
WantedBy=multi-user.target


systemctl daemon-reload
systemctl enable snort
systemctl start snort
systemctl status snort


vi /lib/systemd/system/guardian.service

[Unit]
Description=Guardian Daemon
Requires=snort.service
After=syslog.target network.target

[Service]
Type=simple
ExecStart=/usr/bin/perl /usr/local/bin/guardian.pl -c /etc/snort/guardian.conf

[Install]
WantedBy=multi-user.target


systemctl daemon-reload
systemctl enable guardian
systemctl start guardian
systemctl status guardian
```