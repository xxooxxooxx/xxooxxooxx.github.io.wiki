# Custom Feeds  
+ SDK init   
```
cd ~
mkdir -p openwrt/custom-feed
cd sdk
./scripts/feeds update -a
./scripts/feeds install -a
```
+ Custom Feeds  
```
vi feeds.conf.default
src-link custom /home/user/openwrt/custom-feed

./scripts/feeds update custom
./scripts/feeds install -a -p custom

./scripts/feeds list -s
./scripts/feeds list -r custom

find ./package -name tinc
./scripts/feeds uninstall tinc

./scripts/feeds install -p custom tinc
find ./package -name tinc

make package/tinc/{clean,compile} V=s -j

ls bin/packages/x86_64/custom/ -alh
total 580K
drwxr-xr-x 2 user user  12K 1月  13 23:40 .
drwxr-xr-x 8 user user 4.0K 1月  13 14:02 ..
-rw-r--r-- 1 user user 4.4K 1月  13 23:23 strongswan-mod-bypass-lan_5.8.0-2_x86_64.ipk
-rw-r--r-- 1 user user 235K 1月  13 10:50 tinc_1.1pre17-1_x86_64.ipk
-rw-r--r-- 1 user user 268K 1月  13 11:06 trojan_1.14.0-1_x86_64.ipk
-rw-r--r-- 1 user user  51K 1月  13 11:17 vlmcsd_svn1112-1_x86_64.ipk

make package/index V=s

ls bin/packages/x86_64/custom/ -alh
total 592K
drwxr-xr-x 2 user user  12K 1月  13 23:41 .
drwxr-xr-x 8 user user 4.0K 1月  13 14:02 ..
-rw-r--r-- 1 user user 1.6K 1月  13 23:41 Packages
-rw-r--r-- 1 user user  797 1月  13 23:41 Packages.gz
-rw-r--r-- 1 user user 2.0K 1月  13 23:41 Packages.manifest
-rw-r--r-- 1 user user 4.4K 1月  13 23:23 strongswan-mod-bypass-lan_5.8.0-2_x86_64.ipk
-rw-r--r-- 1 user user 235K 1月  13 10:50 tinc_1.1pre17-1_x86_64.ipk
-rw-r--r-- 1 user user 268K 1月  13 11:06 trojan_1.14.0-1_x86_64.ipk
-rw-r--r-- 1 user user  51K 1月  13 11:17 vlmcsd_svn1112-1_x86_64.ipk

./staging_dir/host/bin/usign -G -p bin/packages/x86_64/custom/public.key -s private.key

ls bin/packages/x86_64/custom/public.key -al
-rw-rw-r-- 1 user user 104 1月  13 23:45 bin/packages/x86_64/custom/public.key

./staging_dir/host/bin/usign -S -m bin/packages/x86_64/custom/Packages -s private.key -x bin/packages/x86_64/custom/Packages.sig

ls bin/packages/x86_64/custom/ -alh
total 600K
drwxr-xr-x 2 user user  12K 1月  13 23:46 .
drwxr-xr-x 8 user user 4.0K 1月  13 14:02 ..
-rw-r--r-- 1 user user 1.6K 1月  13 23:41 Packages
-rw-r--r-- 1 user user  797 1月  13 23:41 Packages.gz
-rw-r--r-- 1 user user 2.0K 1月  13 23:41 Packages.manifest
-rw-rw-r-- 1 user user  151 1月  13 23:46 Packages.sig
-rw-rw-r-- 1 user user  104 1月  13 23:45 public.key
-rw-r--r-- 1 user user 4.4K 1月  13 23:23 strongswan-mod-bypass-lan_5.8.0-2_x86_64.ipk
-rw-r--r-- 1 user user 235K 1月  13 10:50 tinc_1.1pre17-1_x86_64.ipk
-rw-r--r-- 1 user user 268K 1月  13 11:06 trojan_1.14.0-1_x86_64.ipk
-rw-r--r-- 1 user user  51K 1月  13 11:17 vlmcsd_svn1112-1_x86_64.ipk

client 
#customfeeds
src/gz custompackages http://xxxxxxx.xxx/custompackages

wget http://xxxxxxx.xxx/custompackages/public.key
opkg-key add public.key
```

# image builder  
+ init 
```
cd imagebuilder

vi repositories.conf
src custom file:///home/user/openwrt-sdk-19.07.0-x86-64_gcc-7.5.0_musl.Linux-x86_64/bin/packages/x86_64/custom

vi .config 
CONFIG_TARGET_ROOTFS_PARTSIZE=512

make image PROFILE=Generic \
           PACKAGES="luci luci-i18n-base-zh-cn luci-theme-openwrt vlmcsd trojan tinc" \
           FILES=files/ \
           DISABLED_SERVICES="led tinc"
```