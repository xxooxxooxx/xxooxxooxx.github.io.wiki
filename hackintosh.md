+ image & convert
https://github.com/kholia/OSX-KVM
```
wget https://raw.githubusercontent.com/kholia/OSX-KVM/master/fetch-macOS.py
python fetch-macOS.py

apt-get install qemu-utils dmg2img

dmg2img BaseSystem.dmg BaseSystem.img
qemu-img convert BaseSystem.img -O vmdk BaseSystem.vmdk

root@test:~# file BaseSystem.*
BaseSystem.dmg:  zlib compressed data
BaseSystem.img:  DOS/MBR boot sector; partition 1 : ID=0xee, start-CHS (0x3ff,254,63), end-CHS (0x3ff,254,63), startsector 1, 4193799 sectors, extended partition table (last)
BaseSystem.vmdk: VMware4 disk image

```
+ Terminal command to create boot USB
```
sudo /Applications/Install\ macOS\ High\ Sierra.app/Contents/Resources/createinstallmedia --volume /Volumes/Untitled --applicationpath /Applications/Install\ macOS\ High\ Sierra.app --nointeraction

sudo /Applications/Install\ macOS\ Mojave.app/Contents/Resources/createinstallmedia  --volume /Volumes/install_build
```
+ iso boot
```
hdiutil create -o /tmp/HighSierra.cdr -size 8000m -layout SPUD -fs HFS+J
hdiutil attach /tmp/HighSierra.cdr.dmg -noverify -mountpoint /Volumes/install_build
sudo /Applications/Install\ macOS\ High\ Sierra.app/Contents/Resources/createinstallmedia  --volume /Volumes/install_build --applicationpath /Applications/Install\ macOS\ High\ Sierra.app --nointeraction
hdiutil detach "/Volumes/Install macOS High Sierra"
hdiutil convert /tmp/HighSierra.cdr.dmg -format UDTO -o /tmp/HighSierra.iso
mv /tmp/HighSierra.iso.cdr ~/Desktop/HighSierra.iso
rm /tmp/HighSierra.cdr.dmg
```

+ [Clover Bootloader](https://sourceforge.net/projects/cloverefiboot/)  
+ [Clover Configurator](http://mackie100projects.altervista.org/download-clover-configurator/)  
+ [Basic Kext's](https://markwithtech.com/d/43-common-kexts-and-other-downloads-for-hackintosh)  
+ [nVidia Web Driver](https://www.tonymacx86.com/nvidia-drivers/)  
+ [Kext Utility](http://cvad-mac.narod.ru/index/0-4)  
+ [Clover Audio Script](https://github.com/toleda/audio_CloverALC)  
+ [Lilu](https://github.com/vit9696/Lilu)
