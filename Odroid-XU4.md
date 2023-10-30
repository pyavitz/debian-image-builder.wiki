### eMMC woes

If you are unable to boot from the eMMC, after using the write2mmc script, than prep the eMMC with the [odroid recovery](https://wiki.odroid.com/accessory/emmc/recovery_xu4) img.

After following the instructions on the wiki, re-insert the SDCARD (builder img), power on and run `sudo write2mmc`. When done power down, remove the SDCARD and power on again.