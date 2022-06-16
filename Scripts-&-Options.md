#### Write to eMMC
```sh
Supported: Le Potato, NanoPi NEO Plus2, NanoPC-T4, Odroid C4/N2/N2+, Radxa Zero & Renegade
1. Attach eMMC module       # In some cases the module may need to be attached after boot
2. Boot from sdcard
3. Execute: sudo write2mmc
```
#### EEPROM

```sh
Raspberry Pi 4B EEPROM Helper Script
Usage: deb-eeprom -h

	-U	Upgrade eeprom package
	-w	Transfer to USB	# Supported: EXT4, BTRFS and F2FS
	-u	Update script

Note:
Upon install please run 'deb-eeprom -u' before using this script.
```
#### Simple wifi helper (ifupdown)
```sh
Usage: swh -h

	-s	Scan for SSID's
	-u	Bring up interface
	-d	Bring down interface
	-r	Restart interface
	-W	Edit wpa supplicant
	-I	Edit interfaces
```
#### Dynamic frequency scaling
```sh
Usage: governor -h

	-c	Conservative
	-o	Ondemand
	-p	Performance
	-s	Schedutil

	-r	Run
	-u	Update
   
A service runs 'governor -r' during boot.
```
#### Overclocking
* **NanoPC-T4, Odroid N2/+, Radxa Zero & ROCKPro64**

If you decide to overclock the board, make sure you are using passive or active cooling.
```sh
echo "overclock=1" | sudo tee /etc/opt/overclock.txt
sudo service tweaks restart
```
#### Odroid N2 fan control
Install script and service
```sh
sudo wget https://raw.githubusercontent.com/pyavitz/scripts/master/fan-ctrl -P /usr/local/bin
sudo chmod +x $(command -v fan-ctrl)
```
**Debian / Ubuntu**
```sh
sudo tee /etc/systemd/system/odroid-fan-ctrl.service <<EOF
[Unit]
Description=Odroid Fan Control
ConditionPathExists=/usr/local/bin/fan-ctrl

[Service]
ExecStart=/usr/local/bin/fan-ctrl -r &>/dev/null
Type=oneshot
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl enable odroid-fan-ctrl
```
**Devuan**
```sh
sudo wget -cq https://raw.githubusercontent.com/pyavitz/scripts/master/fan-ctrl.init -P /etc/init.d -O /etc/init.d/fan-ctrl
sudo chmod +x /etc/init.d/fan-ctrl
sudo update-rc.d fan-ctrl defaults 2
```
Set trip point
```sh
Odroid N2 Trip Point
Usage: fan-ctrl -h

	-6	65°C
	-5	55°C
	-4	45°C
	-3	35°C

	-r	Run
	-u	Update
   
A service runs 'fan-ctrl -r' during boot.
```
