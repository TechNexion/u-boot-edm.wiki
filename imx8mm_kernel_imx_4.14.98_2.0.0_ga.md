## Compile Kernel:
> make tn_imx8_defconfig    
> make -j4

It generates:

Kernel image:    
(under linux source directory: /arch/arm64/boot/)   
* Image : linux kernel binary 

Device tree blobs:    
(under linux source directory: /arch/arm64/boot/dts/freescale/)   

| Platform | DTB |
| ------------- | :------------- |
| PICO-IMX8MM | imx8mm-pico-pi.dtb | 
|  | imx8mm-pico-pi-ili9881c.dtb |
|  | imx8mm-pico-pi-m4.dtb |
|  | imx8mm-pico-pi-voicehat.dtb |
| FLEX-IMX8MM | flex-imx8mm_defconfig |
|  | imx8mm-flex-pi-ili9881c.dtb |
|  | imx8mm-flex-pi-m4.dtb |
|  | imx8mm-flex-pi-voicehat.dtb |

* `imx8mm-xxx.dtb` : device tree file
* `imx8mm-xxx-ili9881c.dtb` : device tree file for MIPI-DSI panel(ili9881) output   
* `imx8mm-xxx-m4.dtb` : device tree file with enabled cortex-m4
* `imx8mm-xxx-voicehat.dtb` : device tree file with voicehat support

## Specify DTB to be loaded in kernel:

In u-boot prompt:
```
u-boot=> fatls mmc 0
 18104832   Image
    42315   imx8mq-pico-pi.dtb
    45821   imx8mq-pico-pi-voicehat.dtb
u-boot=> setenv fdt_file imx8mq-pico-pi.dtb
u-boot=> saveenv
```