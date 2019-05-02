## Set up boot jumpers for different boot modes
### PICO-IMX8M(SOM) with PICO-PI-IMX8M(Baseboard)
### Boot from serial download
![pico-imx8m-pi_serial_download.png](images/boot_mode/pico-imx8m-pi_serial_download.png)
### Boot from eMMC of CPU module
![pico-imx8m-pi_emmc.png](images/boot_mode/pico-imx8m-pi_emmc.png)
### Boot from SD of CPU module
![pico-imx8m-pi_emmc.png](images/boot_mode/pico-imx8m-pi_sd.png)
## Prepare toolchain for i.MX8

[Prepare toolchain for ARM64](https://www.technexion.com/support/knowledgebase/preparing-a-toolchain-for-building-arm-binaries-on-x86-hosts/)


## Compile u-boot
Supported u-boot branch:
* [tn-imx_v2017.03_4.9.51_imx8m_ga-test](https://github.com/TechNexion/u-boot-edm/tree/tn-imx_v2017.03_4.9.51_imx8m_ga-test)
* [tn-imx_v2017.03_4.9.88_2.0.0_ga-test](https://github.com/TechNexion/u-boot-edm/tree/tn-imx_v2017.03_4.9.88_2.0.0_ga-test)
* [tn-imx_v2018.03_4.14.98_2.0.0_ga-wip](https://github.com/TechNexion/u-boot-edm/tree/tn-imx_v2018.03_4.14.98_2.0.0_ga-wip)
> make pico-8m_defconfig   
> make -j4

## Generate bootloader binary and deploy
For example, if the name of device tree of target platform is 'pico-8m' and we'd like to intstall it into /dev/sdX.
> ./install_uboot_imx8mq.sh -b pico-8m -d /dev/sdX

The final bootloader "flash.bin" will be generated under "./imx-mkimage/iMX8M/".
It includes SPL, U-Boot, dtb file, ARM trusted firmware(bl31.bin), DDR firmware, and HDMI firmware.

## Compile linux kernel
Supported kernel branch:
* [tn-imx_4.9.51_imx8m_ga-test](https://github.com/TechNexion/linux/tree/tn-imx_4.9.51_imx8m_ga-test)
* [tn-imx_4.9.88_2.0.0_ga-test](https://github.com/TechNexion/linux/tree/tn-imx_4.9.88_2.0.0_ga-test)
* [tn-imx_v2018.03_4.14.98_2.0.0_ga-wip](https://github.com/TechNexion/u-boot-edm/tree/tn-imx_v2018.03_4.14.98_2.0.0_ga-wip)
> make tn_imx8_defconfig    
> make -j4

It generates:

Kernel image:    
(under linux source directory: /arch/arm64/boot/)   
* Image : linux kernel binary 

Device tree blobs:    
(under linux source directory: /arch/arm64/boot/dts/freescale/)   
* pico-8m.dtb : device tree file for HDMI output   
* pico-8m-dcss-ili9881c.dtb  : device tree file for MIPI-DSI panel(ili9881) output   

Place Image and *.dtb in the first FAT partition of eMMC/SD.

The QCA wifi driver is an out-of-tree driver:
For QCA9377-3 SDIO interface, please use the driver below:   
* [TechNexion qcacld-2.0 tn-CNSS.LEA.NRT_3.0](https://github.com/TechNexion/qcacld-2.0/tree/tn-CNSS.LEA.NRT_3.0)

## Build Yocto for PICO-IMX8M
* [Yocto 2.2 Morty](https://github.com/TechNexion/edm-yocto-bsp/tree/morty_4.9.y_GA)
* [Yocto 2.4 Rocko](https://github.com/TechNexion/edm-yocto-bsp/tree/rocko_4.9.y_GA)

## Test interfaces in Yocto 2.2/2.4
* [QCA9377 WIFI](Test-WIFI-under-Yocto)
* [QCA9377 BT](Test-BT-under-Yocto-2.4)
* [OV5645 MIPI-CSI2 camera](Test-OV5645-MIPI-CSI2-camera-for-i.mx8)   
* [Video playback with HW decoder](Video-playback-with-HW-decoder-for-i.mx8)

## How to use i.mx mfgtool to flash u-boot/kernel/yocto image into on-board eMMC:
[Use mfgtool to flash eMMC](Use-mfgtool-to-flash-eMMC)

## Change display settings
[Change default display to 5-inch MIPI-DSI panel](imx8m-change-display-mipi-dsi)