### Private Root Servers

+ ZeroTier Install
```
apt update
apt install -y apt-transport-https ca-certificates curl gnupg2
curl -s https://install.zerotier.com | bash
```
+ planet
```
git clone https://github.com/zerotier/ZeroTierOne
cd ZeroTierOne/attic/world
cat /var/lib/zerotier-one/identity.public
vi mkworld.cpp
source ./build.sh
./mkworld
cp world.bin /var/lib/zerotier-one/planet
systemctl restart zerotier-one.service
```
+ ztncui Install
+ https://key-networks.com/ztncui/
```
curl -O https://s3-us-west-1.amazonaws.com/key-networks/deb/ztncui/1/x86_64/ztncui_0.8.6_amd64.deb
apt install ./ztncui_0.8.6_amd64.deb
touch /opt/key-networks/ztncui/.env
chown ztncui:ztncui /opt/key-networks/ztncui/.env
chmod 600 /opt/key-networks/ztncui/.env
usermod -aG zerotier-one ztncui
chmod g+r /var/lib/zerotier-one/authtoken.secret
sh -c "echo ZT_TOKEN=`cat /var/lib/zerotier-one/authtoken.secret` > /opt/key-networks/ztncui/.env"
sh -c "echo 'HTTPS_PORT=3443' >> /opt/key-networks/ztncui/.env"
sh -c "echo 'NODE_ENV=production' >> /opt/key-networks/ztncui/.env"
systemctl restart ztncui
```
+ ZeroTier local.conf
+ https://github.com/zerotier/ZeroTierOne/blob/master/service/README.md