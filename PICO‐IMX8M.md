## Set up boot jumpers for different boot modes
### Boot from serial download
![pico-imx8m-pi_serial_download.png](images/boot_mode/pico-imx8m-pi_serial_download.png)
### Boot from eMMC of CPU module
![pico-imx8m-pi_emmc.png](images/boot_mode/pico-imx8m-pi_emmc.png)
### Boot from SD of CPU module
![pico-imx8m-pi_emmc.png](images/boot_mode/pico-imx8m-pi_sd.png)

## Prepare toolchain for i.MX8
[Prepare toolchain for ARM64](Prepare-toolchain-for-ARM64)


## Compile u-boot
Supported u-boot branch:
* [tn-imx_v2017.03_4.9.51_imx8m_ga-test](https://github.com/TechNexion/u-boot-edm/tree/tn-imx_v2017.03_4.9.51_imx8m_ga-test)
* [tn-imx_v2017.03_4.9.88_2.0.0_ga-test](https://github.com/TechNexion/u-boot-edm/tree/tn-imx_v2017.03_4.9.88_2.0.0_ga-test)
> make pico-8m_defconfig   
> make -j4

## Compile linux kernel
Supported u-boot branch:
* [tn-imx_v2017.03_4.9.51_imx8m_ga-test](https://github.com/TechNexion/u-boot-edm/tree/tn-imx_v2017.03_4.9.51_imx8m_ga-test)
* [tn-imx_v2017.03_4.9.88_2.0.0_ga-test](https://github.com/TechNexion/u-boot-edm/tree/tn-imx_v2017.03_4.9.88_2.0.0_ga-test)
> make pico-8m_defconfig   
> make -j4

## Generate bootloader binary and deploy
For example, if the name of device tree of target platform is 'pico-8m' and we'd like to intstall it into /dev/sdX.
> ./install_uboot_imx8mq.sh -b pico-8m -d /dev/sdX

The final bootloader "flash.bin" will be generated under "./imx-mkimage/iMX8M/".
It includes SPL, U-Boot, dtb file, ARM trusted firmware(bl31.bin), DDR firmware, and HDMI firmware.

## How to use i.mx mfgtool to flash u-boot/kernel/yocto image into on-board eMMC:
[Use mfgtool to flash eMMC](Use-mfgtool-to-flash-eMMC)