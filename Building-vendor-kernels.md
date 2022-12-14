## Building vendor kernels and pulling your source from github

### Supported boards
* Odroid C4/HC4/M1/N2/N2+
* Raspberry Pi
* Radxa Rock5B

### Repositories
* hardkernel (odroid vendor kernel)
* tobetter (odroid mainline kernel)
* raspberrypi
* radxa

### Branches
* hardkernel = odroidg12 (4.9.y) odroidm1 (4.19.y)
* tobetter = odroid (5.15.y and above)
* raspberrypi = rpi (5.15.y and above)
* radxa (check branches)

### How to build (examples)

* Odroid N2 (odroid vendor kernel)
```sh
make kernel version=4.9.y board=odroidn2 repo=hardkernel branch=odroidg12
```
* Odroid M1 (odroid mainline kernel)
```sh
make kernel version=5.18.y board=odroidm1 repo=tobetter branch=odroid
```
* Raspberry Pi
```sh
make kernel version=5.15.y board=raspi4 repo=raspberrypi branch=rpi
```

* Radxa Rock5b
```sh
make kernel version=5.10-gen-rkr3.4 board=rock5b repo=radxa branch=linux
```