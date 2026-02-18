# [usbipd-win](https://github.com/dorssel/usbipd-win/releases)
https://learn.microsoft.com/zh-cn/windows/wsl/connect-usb
```
wsl --version
WSL 版本: 2.6.3.0
内核版本: 6.6.87.2-1
WSLg 版本: 1.0.71
MSRDC 版本: 1.2.6353
Direct3D 版本: 1.611.1-81528511
DXCore 版本: 10.0.26100.1-240331-1435.ge-release
Windows: 10.0.26200.7840
```
## install
```
winget install --interactive --exact dorssel.usbipd-win
```
## PowerShell(Admin)
```
usbipd list
```
```
Connected:
BUSID  VID:PID    DEVICE                                                        STATE
1-4    04b4:0823  USB 输入设备                                                  Not shared
1-11   048d:5702  USB 输入设备                                                  Not shared
1-14   8087:0033  英特尔(R) 无线 Bluetooth(R)                                   Not shared
3-3    1532:0098  USB 输入设备, USB Input Device, Razer DeathAdder Essential    Not shared
3-4    1004:631f  AndroidNet Sooner Single ADB Interface                       Not shared
```
```
usbipd bind --busid 3-4 --force
usbipd list
```
```
Connected:
BUSID  VID:PID    DEVICE                                                        STATE
1-4    04b4:0823  USB 输入设备                                                  Not shared
1-11   048d:5702  USB 输入设备                                                  Not shared
1-14   8087:0033  英特尔(R) 无线 Bluetooth(R)                                   Not shared
3-3    1532:0098  USB 输入设备, USB Input Device, Razer DeathAdder Essential    Not shared
3-4    1004:631f  AndroidNet Sooner Single ADB Interface                       Shared (forced)
```
```
#usbipd attach --wsl --busid 3-4
usbipd attach --wsl --busid 3-4 --auto-attach
```
```
usbipd: info: Using WSL distribution 'Ubuntu-20.04' to attach; the device will be available in all WSL 2 distributions.
usbipd: info: Detected networking mode 'nat'.
usbipd: info: Using IP address 172.21.48.1 to reach the host.
usbipd: info: Starting endless attach loop; press Ctrl+C to quit.
WSL Monitoring host 172.21.48.1 for BUSID: 3-4
WSL 2026-02-18 15:23:06 Device 3-4 is available. Attempting to attach...
WSL 2026-02-18 15:23:06 Failed to attach device 3-4
WSL 2026-02-18 15:23:18 Device 3-4 is available. Attempting to attach...
WSL 2026-02-18 15:23:18 Failed to attach device 3-4
WSL 2026-02-18 15:23:31 Device 3-4 is available. Attempting to attach...
WSL 2026-02-18 15:23:31 Attach command for device 3-4 succeeded.
WSL 2026-02-18 15:23:38 Device 3-4 is now attached.
```
## WSL(Ubuntu 20.04.6 LTS)
```
sudo apt update
sudo apt install --no-install-recommends android-tools-adb fastboot
```
```
lsusb
```
```
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 007: ID 1004:631f LG Electronics, Inc. Optimus Android Phone (Charge Mode)
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```
```
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="1004", MODE="0666", GROUP="plugdev"' | sudo tee /etc/udev/rules.d/51-android.rules
sudo udevadm control --reload-rules
sudo udevadm trigger

sudo adb kill-server
sudo adb devices
```
```
adb devices
```
```
List of devices attached
LMV600TMa14e855a        device
```
```
adb reboot bootloader
```
```
lsusb
```
```
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 008: ID 18d1:d00d Google Inc. Android
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```
```
echo 'SUBSYSTEM=="usb|usbmisc", ATTR{idVendor}=="18d1", ATTR{idProduct}=="d00d", MODE="0666", GROUP="plugdev"' | sudo tee -a /etc/udev/rules.d/51-android.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```
```
fastboot devices
```
```
LMV600TMa14e855a         fastboot
```
## PowerShell(Admin)
```
usbipd detach --busid 3-4
usbipd unbind --busid 3-4
usbipd unbind --all
```







