* Compile Kernel:
> make tn_imx8_defconfig    
> make -j4

It generates:

Kernel image:    
(under linux source directory: /arch/arm64/boot/)   
* Image : linux kernel binary 

Device tree blobs:    
(under linux source directory: /arch/arm64/boot/dts/freescale/)   
* imx8mq-pico-pi.dtb : device tree file for HDMI output   
* imx8mq-pico-pi-dcss-ili9881c.dtb  : device tree file for MIPI-DSI panel(ili9881) output   

Place Image and *.dtb in the first FAT partition of eMMC/SD.