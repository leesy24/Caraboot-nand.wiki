These instructions are for Rambutan board

You will need TFTP server running on your PC. On Linux install package 'tftpd-hpa', on Windows - TFTPD32.
Put sysupgrade image to your TFTP folder.
Reboot or power up Rambutan with serial console running and connected to PC.
U-Boot 2016.01-00029-gbcf8fc0 (May 31 2016 - 16:06:17 +0300)

```
=========================================
Caraboot v3.1-dev (QCA9557, NAND) U-Boot
http://www.8devices.com/
-----------------------------------------
DRAM:  128 MiB
NAND:  128 MiB
*** Warning - bad CRC, using default environment

Net:   eth0, eth1
Hit <ESC> key to stop autoboot:  0 
```
Press <ESC> to enter U-Boot console, press <Ctrl+C> few times to clear console buffer
```
Hit <ESC> key to stop autoboot:  0
ath> INTERRUPT>
ath> <INTERRUPT>
ath> <INTERRUPT>
```
Set IP adresses of TFTP server and device (adjust addresses to match your setup):
```
setenv ipaddr 192.168.1.1; setenv serverip 192.168.1.100
```
Download firmware from TFTP server (file name can be changed if you need)
```
ath> tftpboot 80060000 u-boot.bin
Using eth0 device
TFTP from server 192.168.1.100; our IP address is 192.168.1.1
Filename 'u-boot'.
Load address: 0x80060000
Loading: #################################################################
         #####################################################
         5.6 MiB/s
done
Bytes transferred = 4587520 (0x83000hex)
ath> 
```
```
ath> usb reset
resetting USB...
USB0:   USB EHCI 1.00
scanning bus 0 for devices... 2 USB Device(s) found
USB1:   USB EHCI 1.00
scanning bus 1 for devices... 1 USB Device(s) found
       scanning usb for storage devices... 1 Storage Device(s) found
ath> fatls usb 0:1
            system volume information/
   536576   u-boot.bin 

1 file(s), 1 dir(s)
ath> fatload usb 0:1 80060000 u-boot.bin
reading u-boot.bin
538624 bytes read in 36 ms (14.3 MiB/s)
```
Next step erases old firmware and writes the new one. Only perform it, if previous step was successful and 'Bytes transferred =' matches actual size of firmware image file.
```
ath> nand erase.part u-boot; nand write 80060000 u-boot ${filesize}

NAND erase.part: device 0 offset 0x0, size 0x300000
Erasing at 0x2e0000 -- 100% complete.
OK

NAND write: device 0 offset 0x0, size 0x83000
 536576 bytes written: OK
ath> 
```
* Flashing is done, you can reset the board
```
reset
```
