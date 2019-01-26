Caraboot-nand
========

U-Boot for Rambutan based boards


Build
-------
----

1) Build buildroot toolchain (http://buildroot.org)

Download:
```
cd ~/Caraboot-nand_build
git clone git://git.buildroot.net/buildroot
```
 
Configure:
```
cd buildroot
git checkout tags/2014.08 -b 2014.08
make menuconfig
```
- https://github.com/8devices/Caraboot/issues/2

In Target Options select Target Architecture as MIPS (big endian) and Target Architecture Variant as mips 32r2.
In Toolchain select GCC Compiler version as gcc 4.7.x.
Save and exit.

Build:
```
make
```
----
2) Build Caraboot image

Download:
```
cd ~/Caraboot-nand_build
git clone https://github.com/8devices/Caraboot-nand.git
cd Caraboot-nand/
git checkout caraboot
```
or
```
cd ~/Caraboot-nand_build
git clone https://github.com/8devices/Caraboot-nand.git Caraboot-nand_SGMII_fix
cd Caraboot-nand_SGMII_fix/
git checkout SGMII_fix
```


Build:
```
make rambutan_defconfig
CROSS_COMPILE=~/Caraboot-nand_build/buildroot/output/host/usr/bin/mips-linux- make
```

The bootloader binary will be saved to ```u-boot.bin``` file.
You can now use this file to upgrade your bootloader on Rambutan board.

To build SPI version:
```
make rambutan_spi_defconfig
CROSS_COMPILE=~/Caraboot-nand_build/buildroot/output/host/usr/bin/mips-linux- make
```
