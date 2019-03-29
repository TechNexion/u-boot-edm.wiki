## Test WIFI under Yocto 2.2/2.4:

### WIFI connection
Check if the wifi module is loaded.

For QCA WLAN:
```Bash
~# lsmod    
Module               Size  Used by   
wlan                 4673536  0
```
Run “connmanctl” in interactive mode.
```Bash
~# connmanctl
```
Scan and list the wifi hotspots, then register the agent to handle user requests.
```Bash
connmanctl> scan wifi   
Scan completed for wifi   
connmanctl> services   
    hotspot           wifi_4439c4970d84_544543484e4558494f4e_managed_psk   
   
connmanctl> agent on   
Agent registered  

Connect to the hotspot and enter the passphrase.
  connmanctl> connect wifi_4439c4970d84_544543484e4558494f4e_managed_psk  

 Agent RequestInput wifi_4439c4970d84_544543484e4558494f4e_managed_psk   
   Passphrase = [ Type=psk, Requirement=mandatory, Alternates=[ WPS ] ]   
   WPS = [ Type=wpspin, Requirement=alternate ]   
 Passphrase?   
 Connected wifi_4439c4970d84_544543484e4558494f4e_managed_psk   
Quit the interactive mode of “connmanctl”.   
 connmanctl> quit
```   
Test if wifi actually works.
```Bash
 ~# ping www.google.com   
 PING www.google.com (203.66.124.251): 56 data bytes   
 64 bytes from 203.66.124.251: seq=0 ttl=59 time=4.905 ms   
 64 bytes from 203.66.124.251: seq=1 ttl=59 time=12.278 ms  
 64 bytes from 203.66.124.251: seq=2 ttl=59 time=4.307 ms   
```
For the next boot, connman will automatically connect to the hotspot you used before.

Clean the stored settings of hotspot.
```Bash
~# rm /var/lib/connman/*/settings   
```
Switch off wifi.
```Bash
~# connmanctl disable wifi   
```
Switch on wifi.
```Bash
~# connmanctl enable wifi   
```


