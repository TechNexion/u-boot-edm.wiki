
## Product information
[FLEX-IMX8MM](https://www.technexion.com/products/system-on-modules/flex/flex-modules/detail/FLEX-IMX8M-MINI)

## Set up boot switchs for different boot modes
### FLEX-IMX8MM(SOM) with FLEX-PI(Baseboard)
### Boot from serial download
![flex-imx8m-pi_serial_download.png](images/boot_mode/flex-imx8m-pi_serial_download.png)
### Boot from eMMC of CPU module
![flex-imx8m-pi_emmc.png](images/boot_mode/flex-imx8m-pi_emmc.png)
### Boot from SD of baseboard
![flex-imx8m-pi_sd.png](images/boot_mode/flex-imx8m-pi_sd.png)
## Prepare toolchain for i.MX8

[Prepare toolchain for ARM64](https://www.technexion.com/support/knowledgebase/preparing-a-toolchain-for-building-arm-binaries-on-x86-hosts/)


## Compile u-boot
Supported u-boot branch:
* [tn-imx_v2018.03_4.14.98_2.0.0_ga-wip](https://github.com/TechNexion/u-boot-edm/tree/tn-imx_v2018.03_4.14.98_2.0.0_ga-wip)
```Bash
make flex-imx8mm_defconfig
make -j4
```
## Generate bootloader binary and deploy
For example, if the name of device tree of target platform is 'imx8mm-flex-pi' and we'd like to intstall it into /dev/sdX.
```
./install_uboot_imx8.sh -b imx8mm-flex-pi -d /dev/sdX
```
The final bootloader "flash.bin" will be generated under "./imx-mkimage/iMX8M/".
It includes SPL, U-Boot, dtb file, ARM trusted firmware(bl31.bin), DDR firmware, and HDMI firmware.

## Compile linux kernel
Supported kernel branch:
* [tn-imx_4.14.98_2.0.0_ga-wip](https://github.com/TechNexion/linux/tree/tn-imx_4.14.98_2.0.0_ga-wip)

```
make tn_imx8_defconfig
make -j4
```

It generates:

Kernel image:
(under linux source directory: /arch/arm64/boot/)
* `Image` : linux kernel binary

Device tree blobs:
(under linux source directory: /arch/arm64/boot/dts/freescale/)
* `imx8mm-flex-pi.dtb` : device tree file
* `imx8mm-flex-pi-m4.dtb` : device tree file for cortex-m4
* `imx8mm-flex-pi-ili9881c.dtb` : device tree file for MIPI-DSI panel(ili9881) output
* `imx8mm-flex-pi-ili9881c-m4.dtb` : device tree file for MIPI-DSI panel(ili9881) output and cortex-m4
* `imx8mm-flex-pi-voicehat.dtb` : device tree file for Voice HAT

Place Image and *.dtb in the first FAT partition of eMMC/SD.

The QCA wifi driver is an out-of-tree driver:

For QCA9377-3 SDIO interface, please use the driver below:
* [TechNexion qcacld-2.0 tn-CNSS.LEA.NRT_3.0](https://github.com/TechNexion/qcacld-2.0/tree/tn-CNSS.LEA.NRT_3.0)

## Build Yocto for FLEX-IMX8MM
* [Yocto 2.5 Sumo](https://github.com/TechNexion/edm-yocto-bsp/tree/sumo_4.14.y_GA)

## Test functions in Yocto 2.5
* [QCA9377 WIFI](Test-WIFI-under-Yocto)
* [QCA9377 BT](Test-BT-under-Yocto)
* [OV5645 MIPI-CSI2 camera](Test-OV5645-MIPI-CSI2-camera-for-i.mx8)
* [Video playback with HW decoder](Video-playback-with-HW-decoder-for-i.mx8)

## Use i.mx mfgtool "uuu" to flash yocto image into on-board eMMC:
[Use mfgtool "uuu" to flash eMMC](Use-mfgtool-%22uuu%22-to-flash-eMMC)

## Use u-boot UMS to update kernel and resize partition
[Use UMS to Update kernel and resize partition](Use-UMS-to-Update-kernel-and-resize-partition)

## Run FreeRTOS on Cortex-M4
[Run FreeRTOS on Cortex-M4](https://github.com/TechNexion/freertos-tn/blob/freertos_2.5.x_imx8/README.md)

## Change display settings
[Change default display to 5-inch MIPI-DSI panel for i.mx8mm](imx8mm-change-display-mipi-dsi)

## Test TechNexion VoiceHat
[Test TechNexion VoiceHat](https://github.com/TechNexion/tfa98xx/wiki/TechNexion-VoiceHat)
