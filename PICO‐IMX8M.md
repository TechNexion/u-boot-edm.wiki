## Set up boot jumpers for different boot modes
### Boot from serial download
![pico-imx8m-pi_serial_download.png](images/pico-imx8m-pi_serial_download.png)
### Boot from eMMC of CPU module
![pico-imx8m-pi_emmc.png](images/pico-imx8m-pi_emmc.png)
### Boot from SD of CPU module
![pico-imx8m-pi_emmc.png](images/pico-imx8m-pi_sd.png)

## Prepare toolchain for i.MX8
[Prepare toolchain for ARM64](Prepare-toolchain-for-ARM64)


## Compile u-boot
> make pico-8m_defconfig   
> make -j4

## Generate bootloader binary and deploy
For example, if the name of device tree of target platform is 'pico-8m' and we'd like to intstall it into /dev/sdX.
> ./install_uboot_imx8mq.sh -b pico-8m -d /dev/sdX

The final bootloader "flash.bin" will be generated under "./imx-mkimage/iMX8M/".
It includes SPL, U-Boot, dtb file, ARM trusted firmware(bl31.bin), DDR firmware, and HDMI firmware.