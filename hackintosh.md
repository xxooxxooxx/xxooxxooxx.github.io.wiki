+ dmg image
```
https://github.com/munki/macadmin-scripts
```
+ Terminal command to create boot USB
```
sudo /Applications/Install\ macOS\ High\ Sierra.app/Contents/Resources/createinstallmedia --volume /Volumes/Untitled --applicationpath /Applications/Install\ macOS\ High\ Sierra.app --nointeraction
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
