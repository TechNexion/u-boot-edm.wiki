## Set up boot jumpers for different boot modes
### Boot from serial download
![pico-imx8m-pi_serial_download.png](images/pico-imx8m-pi_serial_download.png)
### Boot from eMMC of CPU module
![pico-imx8m-pi_emmc.png](images/pico-imx8m-pi_emmc.png)
### Boot from SD of CPU module
![pico-imx8m-pi_emmc.png](images/pico-imx8m-pi_sd.png)

## Prepare toolchain for i.MX8
### Download toolchain for ARM64:
[gcc-linaro-6.4.1-2017.11-x86_64_aarch64-linux-gnu.tar.xz](https://releases.linaro.org/components/toolchain/binaries/6.4-2017.11/aarch64-linux-gnu/gcc-linaro-6.4.1-2017.11-x86_64_aarch64-linux-gnu.tar.xz)

### Install toolchain into /opt
> tar xvf gcc-linaro-6.2.1-2016.11-x86_64_aarch64-linux-gnu.tar.xz -C /opt/

### Export environment variables for compiling
> export PATH=$PATH:/opt/gcc-linaro-6.4.1-2017.11-x86_64_aarch64-linux-gnu/bin   
> export ARCH=arm64  
> export CROSS_COMPILE=/opt/gcc-linaro-6.4.1-2017.11-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu- 


## Compile u-boot
> make pico-8m_defconfig   
> make -j4

## Generate bootloader binary and deploy
For example, if the name of device tree of target platform is 'pico-8m' and we'd like to intstall it into /dev/sdX.
> ./install_uboot_imx8mq.sh -b pico-8m -d /dev/sdX

The final bootloader "flash.bin" will be generated under "./imx-mkimage/iMX8M/".
It includes SPL, U-Boot, dtb file, ARM trusted firmware(bl31.bin), DDR firmware, and HDMI firmware.