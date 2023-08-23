```
#xrdp
sudo apt install xrdp -y
sudo systemctl status xrdp
sudo usermod -a -G ssl-cert xrdp

sudo vi /etc/xrdp/startwm.sh

cat <<EOF > ~/.xsessionrc
export DESKTOP_SESSION=ubuntu
export GNOME_SHELL_SESSION_MODE=ubuntu
export XDG_CURRENT_DESKTOP=ubuntu:GNOME
export XDG_CONFIG_DIRS=/etc/xdg/xdg-ubuntu:/etc/xdg
export XDG_DATA_DIRS="/usr/share/ubuntu:/usr/local/share/:/usr/share/:/var/lib/snapd/desktop"
EOF

sudo bash
cat >/etc/polkit-1/localauthority/50-local.d/45-allow-colord.pkla <<EOF
[Allow Colord all Users]
Identity=unix-user:*
Action=org.freedesktop.color-manager.create-device;org.freedesktop.color-manager.create-profile;org.freedesktop.color-manager.delete-device;org.freedesktop.color-manager.delete-profile;org.freedesktop.color-manager.modify-device;org.freedesktop.color-manager.modify-profile
ResultAny=no
ResultInactive=no
ResultActive=yes
EOF

sudo apt install build-essential dpkg-dev libpulse-dev git autoconf libtool
https://github.com/neutrinolabs/pulseaudio-module-xrdp/wiki/Build-on-Debian-or-Ubuntu

#vpn
sudo apt install network-manager-openconnect-gnome network-manager-openvpn-gnome network-manager-vpnc-gnome network-manager-iodine-gnome
sudo apt install network-manager-strongswan libcharon-extra-plugins strongswan-libcharon

#multimedia codecs
sudo apt install ubuntu-restricted-extras

```