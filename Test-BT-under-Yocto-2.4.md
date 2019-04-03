## Test BT under Yocto 2.2/2.4/2.5:
Make sure bluetooth device for testing is able to be scanned.  
Load bluetooth firmware into BT chip via UART and need to wait few secs to complete.  

### BT Scan
For PICO-IMX8MQ:
> :~# hciattach -t 30 /dev/ttymxc1 any 115200 flow &   
> Setting TTY to N_HCI line discipline   
> Device setup complete  

For PICO-IMX8MM:
> :~# hciattach -t 30 /dev/ttymxc0 any 115200 flow &   
> Setting TTY to N_HCI line discipline   
> Device setup complete  

Check if interface “hci” device node exist.
> ~# hciconfig -a   
> hci0:   Type: Primary  Bus: UART   
>         BD Address: 00:1F:7B:31:01:47  ACL MTU: 1024:7  SCO MTU: 60:8   
>         UP RUNNING   
>         RX bytes:684 acl:0 sco:0 events:39 errors:0   
>         TX bytes:995 acl:0 sco:0 commands:39 errors:0   
>         Features: 0xff 0xfe 0x8f 0xfe 0xd8 0x3f 0x5b 0x87   
>         Packet type: DM1 DM3 DM5 DH1 DH3 DH5 HV1 HV2 HV3   
>         Link policy: RSWITCH HOLD SNIFF   
>         Link mode: SLAVE ACCEPT   
>         Name: 'pico-imx8m'   
>         Class: 0x200000   
>         Service Classes: Audio   
>         Device Class: Miscellaneous,   
>         HCI Version: 4.1 (0x7)  Revision: 0x0   
>         LMP Version: 4.1 (0x7)  Subversion: 0x25a   
>         Manufacturer: Qualcomm (29)   

Bring hci interface up.
> ~# hciconfig hci0 up

Scan the bluetooth device.
> ~# hcitool -i hci0 scan   
> Scanning ...   
>         20:74:CF:27:82:56       TREKZ Titanium by AfterShokz   