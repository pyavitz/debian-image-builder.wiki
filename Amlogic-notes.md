* **Radxa Zero:** [Maskrom](https://wiki.radxa.com/Zero/dev/maskrom#Enable_maskrom) \ [Fastboot](https://wiki.radxa.com/Zero/dev/u-boot#Run_U-boot) \ [Wifi](https://github.com/pyavitz/debian-image-builder/tree/feature/patches/amlogic/rzero/wifi)

```sh
You may need to erase Android from; or flash mainline u-boot to; the eMMC before booting from SD.
I found using fastboot to be the quickest and easiest method when using Linux.
```

*Put the device in maskrom mode and run `lsusb` to verify.*
```sh
Bus 001 Device 048: ID 1b8e:c003 Amlogic, Inc. GX-CHIP
```
*Run the following to flash mainline u-boot. When done. power down board, insert SD and power on.*
```sh
sudo apt update; sudo apt install -y python3-pip fastboot
sudo pip3 install pyamlboot --upgrade
wget -cq https://github.com/pyavitz/debian-image-builder/raw/feature/files/boot/uboot/radxazero/fastboot-loader.bin
wget -cq https://github.com/pyavitz/debian-image-builder/raw/feature/files/boot/uboot/radxazero/u-boot.bin
boot-g12.py fastboot-loader.bin
sudo fastboot flash 0x200 u-boot.bin
sudo fastboot reboot
```
* **Radxa Zero:** LED Overlay Support (rev 1.5 is gpio 10)
```sh
fdtoverlays ../amlogic/overlays/meson-g12a-gpio-8-led.dtbo
fdtoverlays ../amlogic/overlays/meson-g12a-gpio-10-led.dtbo
```
* **Amlogic:** G12A/B SM1 Audio
```sh
sudo amixer sset 'FRDDR_A SINK 1 SEL' 'OUT 1'
sudo amixer sset 'FRDDR_A SRC 1 EN' 'on'
sudo amixer sset 'TDMOUT_B SRC SEL' 'IN 0'
sudo amixer sset 'TOHDMITX I2S SRC' 'I2S B'
sudo amixer sset 'TOHDMITX' 'on'
sudo amixer sset 'FRDDR_B SINK 1 SEL' 'OUT 2'
sudo amixer sset 'FRDDR_B SRC 1 EN' 'on'
sudo amixer sset 'FRDDR_C SINK 1 SEL' 'OUT 3'
sudo amixer sset 'FRDDR_C SRC 1 EN' 'on'
sudo alsactl store
```