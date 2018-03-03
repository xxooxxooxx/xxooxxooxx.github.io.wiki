+ 如何进入 UEFI   
在关机状态下，按住“音量+”不放，在按一下开机键，当看到 Surface logo 时松开“音量+”即可。  

+ 如何U盘启动  
在关机状态下，按住“音量-”不放，在按一下开机键，当看到 Surface logo 时松开“音量-”即可。  

+ Surface Pro 能不能使用windows 10 企业版或者教育版光盘镜像?   
使用[rufus](https://rufus.akeo.ie/)制作一个UEFI启动U盘，正常安装以后在安装相应的
[drivers and firmware](https://support.microsoft.com/en-us/help/4023482/surface-download-drivers-and-firmware-for-surface)

+ 如何重新分区磁盘  
请看 [UEFI/GPT-based hard drive partitions](https://docs.microsoft.com/zh-cn/windows-hardware/manufacture/desktop/configure-uefigpt-based-hard-drive-partitions#relatedsamplefiles)  

+ 备用  
Windows 10启动盘，安装界面按 **SHIFT + F10** 可以打开一个 CMD.  
[DiskPart 命令参考](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-vista/cc766465(v=ws.10))     
```   
rem == CreatePartitions-UEFI.txt ==
rem == These commands are used with DiskPart to
rem    create four partitions
rem    for a UEFI/GPT-based PC.
rem    Adjust the partition sizes to fill the drive
rem    as necessary. ==
select disk 0
clean
convert gpt
rem == 1. System partition =========================
create partition efi size=100
rem    ** NOTE: For Advanced Format 4Kn drives,
rem               change this value to size = 260 ** 
format quick fs=fat32 label="System"
assign letter="S"
rem == 2. Microsoft Reserved (MSR) partition =======
create partition msr size=16
rem == 3. Windows partition ========================
rem ==    a. Create the Windows partition ==========
create partition primary 
rem ==    b. Create space for the recovery tools ===
shrink minimum=500
rem       ** NOTE: Update this size to match the
rem                size of the recovery tools 
rem                (winre.wim) plus free space                   **
rem ==    c. Prepare the Windows partition ========= 
format quick fs=ntfs label="Windows"
assign letter="W"
rem === 4. Recovery tools partition ================
create partition primary
format quick fs=ntfs label="Recovery tools"
assign letter="R"
set id="de94bba4-06d1-4d40-a16a-bfd50179d6ac"
gpt attributes=0x8000000000000001
list volume
exit
```   
```   
DiskPart /s F:\CreatePartitions-UEFI.txt
```   

+ 如何使用 BitLocker 加密 C盘  
1.确保 TPM 设备在 UEFI 里没有被关闭。  
2.确认 Recovery tools partition 分区能正常工作，如果磁盘不存在 Recovery tools partition 分区，那么在启用 BitLocker 时会自动的在磁盘末尾生成。如果在启用 BitLocker 前已经存在 Recovery tools partition 分区，但因为某种原因分区工作不正常，那么启用 BitLocker 会失败。   

+ 随机关机故障  
系统以及驱动更新到最新版。  

+ TF卡设备盘符随机弹出  
设备管理器->通用串行总线: USB3.0 cardReader->右键更新驱动程序->手动选择驱动程序->USB大容量储存设备。  

+ 安装 Bash  
[Windows Subsystem for Linux Documentation](https://docs.microsoft.com/zh-cn/windows/wsl/about)  