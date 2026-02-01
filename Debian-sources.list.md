### Debian 7 (Wheezy)
```
deb http://archive.debian.org/debian/ wheezy main contrib non-free
# deb-src http://archive.debian.org/debian/ wheezy main contrib non-free

deb http://archive.debian.org/debian-security/ wheezy/updates main contrib non-free
# deb-src http://archive.debian.org/debian-security/ wheezy/updates main contrib non-free

deb http://archive.debian.org/debian/ wheezy-backports main contrib non-free
# deb-src http://archive.debian.org/debian/ wheezy-backports main contrib non-free
```
```
#关闭有效期检查
cat >/etc/apt/apt.conf.d/99no-check-valid-until<<EOF
Acquire::Check-Valid-Until "false";
EOF
```
```
apt-get update -o Acquire::Check-Valid-Until=false --allow-releaseinfo-change
apt-get install debian-archive-keyring
```
```
#Backports 使用方法
apt-get install -t wheezy-backports nginx
```
### Debian 8 (Jessie)
```
deb http://archive.debian.org/debian/ jessie main contrib non-free
# deb-src http://archive.debian.org/debian/ jessie main contrib non-free

deb http://archive.debian.org/debian-security/ jessie/updates main contrib non-free
# deb-src http://archive.debian.org/debian-security/ jessie/updates main contrib non-free

deb http://archive.debian.org/debian/ jessie-backports main contrib non-free
# deb-src http://archive.debian.org/debian/ jessie-backports main contrib non-free
```
### Debian 9 (Stretch)
```
deb http://archive.debian.org/debian/ stretch main contrib non-free
# deb-src http://archive.debian.org/debian/ stretch main contrib non-free

deb http://archive.debian.org/debian-security/ stretch/updates main contrib non-free
# deb-src http://archive.debian.org/debian-security/ stretch/updates main contrib non-free

deb http://archive.debian.org/debian/ stretch-backports main contrib non-free
# deb-src http://archive.debian.org/debian/ stretch-backports main contrib non-free
```
### Debian 10 (Buster)
```
deb http://archive.debian.org/debian/ buster main contrib non-free
# deb-src http://archive.debian.org/debian/ buster main contrib non-free

deb http://archive.debian.org/debian-security/ buster/updates main contrib non-free
# deb-src http://archive.debian.org/debian-security/ buster/updates main contrib non-free

deb http://archive.debian.org/debian/ buster-updates main contrib non-free
# deb-src http://archive.debian.org/debian/ buster-updates main contrib non-free

deb http://archive.debian.org/debian/ buster-backports main contrib non-free
# deb-src http://archive.debian.org/debian/ buster-backports main contrib non-free
```
### Debian 11 (Bullseye)
```
deb http://deb.debian.org/debian bullseye main contrib non-free
# deb-src http://deb.debian.org/debian bullseye main contrib non-free

deb http://deb.debian.org/debian bullseye-updates main contrib non-free
# deb-src http://deb.debian.org/debian bullseye-updates main contrib non-free

# deb http://deb.debian.org/debian bullseye-proposed-updates main contrib non-free
# deb-src http://deb.debian.org/debian bullseye-proposed-updates main contrib non-free

deb http://security.debian.org/debian-security/ bullseye-security main contrib non-free
# deb-src http://security.debian.org/debian-security/ bullseye-security main contrib non-free

deb http://deb.debian.org/debian bullseye-backports main contrib non-free
# deb-src http://deb.debian.org/debian bullseye-backports main contrib non-free
```
### Debian 12 (Bookworm)
```
deb https://deb.debian.org/debian/ bookworm contrib main non-free non-free-firmware
# deb-src https://deb.debian.org/debian/ bookworm contrib main non-free non-free-firmware

deb https://deb.debian.org/debian/ bookworm-updates contrib main non-free non-free-firmware
# deb-src https://deb.debian.org/debian/ bookworm-updates contrib main non-free non-free-firmware

# deb https://deb.debian.org/debian/ bookworm-proposed-updates contrib main non-free non-free-firmware
# deb-src https://deb.debian.org/debian/ bookworm-proposed-updates contrib main non-free non-free-firmware

deb https://security.debian.org/debian-security/ bookworm-security contrib main non-free non-free-firmware
# deb-src https://security.debian.org/debian-security/ bookworm-security contrib main non-free non-free-firmware

deb https://deb.debian.org/debian/ bookworm-backports contrib main non-free non-free-firmware
# deb-src https://deb.debian.org/debian/ bookworm-backports contrib main non-free non-free-firmware
```
### Debian 13 (Trixie) (/etc/apt/sources.list.d/debian.sources deb822 Format)
```
deb https://deb.debian.org/debian/ trixie contrib main non-free non-free-firmware
deb-src https://deb.debian.org/debian/ trixie contrib main non-free non-free-firmware

deb https://deb.debian.org/debian/ trixie-updates contrib main non-free non-free-firmware
deb-src https://deb.debian.org/debian/ trixie-updates contrib main non-free non-free-firmware

# deb https://deb.debian.org/debian/ trixie-proposed-updates contrib main non-free non-free-firmware
# deb-src https://deb.debian.org/debian/ trixie-proposed-updates contrib main non-free non-free-firmware

deb https://security.debian.org/debian-security/ trixie-security contrib main non-free non-free-firmware
deb-src https://security.debian.org/debian-security/ trixie-security contrib main non-free non-free-firmware

# deb https://deb.debian.org/debian/ trixie-backports contrib main non-free non-free-firmware
# deb-src https://deb.debian.org/debian/ trixie-backports contrib main non-free non-free-firmware
```
```
apt modernize-sources
```
+ /etc/apt/sources.list.d/debian.sources
```
Types: deb deb-src
URIs: https://deb.debian.org/debian/
Suites: trixie
Components: contrib main non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb deb-src
URIs: https://deb.debian.org/debian/
Suites: trixie-updates
Components: contrib main non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb deb-src
URIs: https://security.debian.org/debian-security/
Suites: trixie-security
Components: contrib main non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
```