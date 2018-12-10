```
D:\adt-bundle-windows-x86_64-20140702\sdk\platform-tools>adb start-server

D:\adt-bundle-windows-x86_64-20140702\sdk\platform-tools>adb shell
shell@trltechnzh:/ $ cat /proc/partitions
cat /proc/partitions
major minor  #blocks  name

   7        0      32768 loop0
   7        1      30292 loop1
   7        2      38648 loop2
   7        3      21936 loop3
 253        0    1048576 vnswap0
 179        0   15388672 mmcblk0
 179        1      19456 mmcblk0p1
 179        2      66464 mmcblk0p2
 179        3        512 mmcblk0p3
 179        4        512 mmcblk0p4
 179        5         64 mmcblk0p5
 179        6         32 mmcblk0p6
 179        7       2048 mmcblk0p7
 179        8        512 mmcblk0p8
 179        9        512 mmcblk0p9
 179       10       4096 mmcblk0p10
 179       11       6144 mmcblk0p11
 179       12      10240 mmcblk0p12
 179       13      14336 mmcblk0p13
 179       14       4096 mmcblk0p14
 179       15       4096 mmcblk0p15
 179       16          4 mmcblk0p16
 179       17      17408 mmcblk0p17
 179       18      19456 mmcblk0p18
 179       19       8180 mmcblk0p19
 179       20       1024 mmcblk0p20
 179       21          8 mmcblk0p21
 179       22       4096 mmcblk0p22
 179       23       8192 mmcblk0p23
 179       24       9216 mmcblk0p24
 179       25    3407872 mmcblk0p25
 179       26     204800 mmcblk0p26
 179       27   11571180 mmcblk0p27
 179       32       4096 mmcblk0rpmb
 179       64   62533632 mmcblk1
 179       65   62532608 mmcblk1p1
 254        0      30292 dm-0
 254        1      38648 dm-1
 254        2      21936 dm-2


shell@trltechnzh:/ $ ls -al /dev/block/platform/msm_sdcc.1/by-name
ls -al /dev/block/platform/msm_sdcc.1/by-name
lrwxrwxrwx root     root              2014-04-24 12:11 aboot -> /dev/block/mmcblk0p7
lrwxrwxrwx root     root              2014-04-24 12:11 apnhlos -> /dev/block/mmcblk0p1
lrwxrwxrwx root     root              2014-04-24 12:11 boot -> /dev/block/mmcblk0p17
lrwxrwxrwx root     root              2014-04-24 12:11 cache -> /dev/block/mmcblk0p26
lrwxrwxrwx root     root              2014-04-24 12:11 cp2_modem -> /dev/block/mmcblk0p22
lrwxrwxrwx root     root              2014-04-24 12:11 dbi -> /dev/block/mmcblk0p5
lrwxrwxrwx root     root              2014-04-24 12:11 ddr -> /dev/block/mmcblk0p6
lrwxrwxrwx root     root              2014-04-24 12:11 efs -> /dev/block/mmcblk0p13
lrwxrwxrwx root     root              2014-04-24 12:11 fota -> /dev/block/mmcblk0p19
lrwxrwxrwx root     root              2014-04-24 12:11 mdm1m9kefs1 -> /dev/block/mmcblk0p14
lrwxrwxrwx root     root              2014-04-24 12:11 mdm1m9kefs2 -> /dev/block/mmcblk0p15
lrwxrwxrwx root     root              2014-04-24 12:11 mdm1m9kefs3 -> /dev/block/mmcblk0p10
lrwxrwxrwx root     root              2014-04-24 12:11 mdm1m9kefsc -> /dev/block/mmcblk0p16
lrwxrwxrwx root     root              2014-04-24 12:11 misc -> /dev/block/mmcblk0p20
lrwxrwxrwx root     root              2014-04-24 12:11 modem -> /dev/block/mmcblk0p2
lrwxrwxrwx root     root              2014-04-24 12:11 pad -> /dev/block/mmcblk0p11
lrwxrwxrwx root     root              2014-04-24 12:11 param -> /dev/block/mmcblk0p12
lrwxrwxrwx root     root              2014-04-24 12:11 persdata -> /dev/block/mmcblk0p24
lrwxrwxrwx root     root              2014-04-24 12:11 persist -> /dev/block/mmcblk0p23
lrwxrwxrwx root     root              2014-04-24 12:11 recovery -> /dev/block/mmcblk0p18
lrwxrwxrwx root     root              2014-04-24 12:11 rpm -> /dev/block/mmcblk0p8
lrwxrwxrwx root     root              2014-04-24 12:11 sbl1 -> /dev/block/mmcblk0p3
lrwxrwxrwx root     root              2014-04-24 12:11 sbl1bak -> /dev/block/mmcblk0p4
lrwxrwxrwx root     root              2014-04-24 12:11 ssd -> /dev/block/mmcblk0p21
lrwxrwxrwx root     root              2014-04-24 12:11 system -> /dev/block/mmcblk0p25
lrwxrwxrwx root     root              2014-04-24 12:11 tz -> /dev/block/mmcblk0p9
lrwxrwxrwx root     root              2014-04-24 12:11 userdata -> /dev/block/mmcblk0p27


1blocks=1KB


boot -> /dev/block/mmcblk0p17 17408
recovery -> /dev/block/mmcblk0p18 19456
system -> /dev/block/mmcblk0p25 3407872
userdata -> /dev/block/mmcblk0p27 11571180
cache -> /dev/block/mmcblk0p26 204800

BOARD_BOOTIMAGE_PARTITION_SIZE     := 0x001100000
BOARD_RECOVERYIMAGE_PARTITION_SIZE := 0x001300000
BOARD_SYSTEMIMAGE_PARTITION_SIZE   := 0x0D0000000
BOARD_USERDATAIMAGE_PARTITION_SIZE := 0x2C23FB000
BOARD_CACHEIMAGE_PARTITION_SIZE    := 0x00C800000
BOARD_FLASH_BLOCK_SIZE := 131072
```