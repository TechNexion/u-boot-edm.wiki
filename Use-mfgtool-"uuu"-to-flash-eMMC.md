## mfgtool usage
[MFGtool](https://github.com/NXPmicro/mfgtools) is the manufacturing tool provided by NXP.
Here the mfgtool we use is mfgtools 3.0 - "uuu".
This tool is able to be executed under windows and linux environment.

## Supported platform
* [PICO-IMX8MM](https://www.technexion.com/products/system-on-modules/pico/pico-compute-modules/detail/PICO-IMX8M-MINI)

## Download mfgtool "uuu" from NXP github:
https://github.com/NXPmicro/mfgtools/releases

For more information about how to use "uuu", 
please refer to `UUU.pdf` in the link above.

## Use "uuu" to flash Yocto release image under Linux
1. Install required packages for executing mfgtool
> sudo apt-get install libusb-1.0.0-dev libzip-dev libbz2-dev

2. First, Set the boot jumpers to serial download mode.
Then, attach a USB Type-C peripheral cable to the board, and the other end to the host PC. 

3. Download Yocto release image from [TechNexion FTP](ftp://ftp.technexion.net/demo_software/).

4. Extract xxx_yocto_xxx.zip, and there are `bootloader binary` and `yocto image` inside.  
![uuu_linux_demo_01.png](images/uuu/uuu_linux_demo_01.png)

5. Excute `uuu` to activate flashing process. 

(You can choose to use the `uuu` inside the xxx_yocto_xxx.zip or the `uuu` downloaded from [MFGtool github](https://github.com/NXPmicro/mfgtools)) 
> sudo ./uuu/linux64/uuu -b emmc_all imx-boot-pico-imx8mm-sd.bin fsl-image-qt5-validation-imx-pico-imx8mm.sdcard.bz2/*
![uuu_linux_demo_02.png](images/uuu/uuu_linux_demo_02.png)

If the boardisn't detected it will show "No Device Connected":   
![mfgtool_win_exe.png](images/mfgtool/mfgtool_win_op_1.png)

If the board is detected it will show "HID-compliant device":   
![mfgtool_win_exe.png](images/mfgtool/mfgtool_win_op_2.png)

Then, press "Start" button to start to load mfgtool firmware, when it completes:   
![mfgtool_win_exe.png](images/mfgtool/mfgtool_win_op_3.png)

Eventually, you will see a new removable storage device shown in the file manager.   
![mfgtool_win_exe.png](images/mfgtool/mfgtool_win_op_4.png)

There are several useful flashing tools under MS windows:
* [Win32diskimager](https://sourceforge.net/projects/win32diskimager/)
* [Etcher](https://etcher.io/)

## Use mfgtool under MS Windows
1. Install required packages for executing mfgtool
Requirement:
- libusb-1.0-0-dev
- libusb-1.0-0

Usage:
> ./linux-runvbs.sh <vbs file> to kick off mfgtool for specific platform.  
or 
> launch ./linux-cvbs.sh to covert all vbs to bash scripts.  

2. First, attach a USB Type-C peripheral cable to the board, and the other end to the host PC. 
Then, Set the boot jumpers to serial download mode.

3. Extract the mfgtool.zip and execute MfgTool in the folder "mfgtools"

> chmod a+x mfgtoolcli   
> sudo bash ./linux-runvbs.sh mfgtool2-pico_imx8-use_eMMC_as_usb_mass_storage.vbs   

![mfgtool_linux_op_1.png](images/mfgtool/mfgtool_linux_op_1.png)

4. Wait about 15 sec, then you can use "lsblk" command to check if there is new block device shown.

Use "dd" command or [bmaptool](https://github.com/intel/bmap-tools) to flash image into eMMC.
