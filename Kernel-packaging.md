### Kernel packaging

This is put together by a set of variables found in the `lib/boards/$board` file. Those variables are used to create another set of variables, which are sourced by the builddeb/mkdebian scripts.
```sh
pkgvars example:
device_tree="rk3399-nanopc-t4.dtb"
platform="rockchip"
series_name="rk3399"
linux_name="linux-image-rk3399"
headers_name="linux-headers-rk3399"
linux_path="usr/lib/linux-image-rk3399/rockchip"
dtb_path="usr/lib/linux-image-rk3399/rockchip/rk3399-nanopc-t4.dtb"
overlays_path="usr/lib/linux-image-rk3399/rockchip/overlays"
boot_path="boot/rockchip/"
install_devicetree="boot/rockchip/rk3399-nanopc-t4.dtb"
install_overlays="boot/rockchip/"
```
This helps to automate the process of building kernel packages for respective boards.

### Standard packaging

The `standard_packaging=` switch can be found in the userdata.txt file and dictate the naming scheme of the kernel packages created. Using the above pkgvars in this example the following options would be available.

```sh
standard_packaging=1
linux-image-rk3399_$version_$arch.deb
linux-headers-rk3399_$version_$arch.deb

standard_packaging=0
rockchip64-linux-image_$version_$arch.deb
rockchip64-linux-headers_$version_$arch.deb
```

Standard packaging is more dynamic and adds the Series of the SoC to the name of the package. At the end of the day it comes down to the user of the builder, so if you have no preference I would just use standard.

NOTE: These two naming conventions can not be intermingled. One must purge the other, before installing the new.