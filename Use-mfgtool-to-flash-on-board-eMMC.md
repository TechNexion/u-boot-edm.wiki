## mfgtool usage
[MFGtool](https://github.com/NXPmicro/mfgtools) is the manufacturing tool provided by NXP.
Here the mfgtool we use is mfgtool2.
This tool is able to be executed under windows and linux environment.
We customize the ramdisk of mfgtool firmware to mount on-boared eMMC as USB mass storage.
It makes the eMMC accessed by host PC to provide a easy way to flash u-boot, linux kernel or yocto/android/ubuntu release image.

## Supported platform
* PICO-IMX8M

## Download mfgtool from TechNexon FTP


## Use mfgtool under windows
1. First attach a USB Type-C peripheral cable to the board, and the other end to the host PC. 
Then, Set the boot jumpers to serial download mode.
2. Extract the mfgtool.zip and execute MfgTool2.exe in the folder.
![mfgtool_win_exe.png](images/mfgtool/mfgtool_win_exe.png)
