## Building vendor kernels and pulling your source from github

### Supported boards
* Odroid C4/HC4/M1/N2/N2+
* Raspberry Pi 4B

### Repositories
* hardkernel (odroid vendor kernel)
* tobetter (odroid mainline kernel)
* raspberrypi

### Branches
* hardkernel = odroidg12 (4.9.y) odroidm1 (4.19.y)
* tobetter = odroid (5.15.y and above)
* raspberrypi = rpi (5.15.y and above)

### How to build

* Odroid N2 Example (odroid vendor kernel)
* Change the kernel version: `5.15.40` to `4.9.y`
```sh
make kernel board=odroidn2 repo=hardkernel branch=odroidg12
```
* Odroid M1 Example (odroid mainline kernel)
* Change the kernel version: `5.15.40` to `5.18.y`
```sh
make kernel board=odroidm1 repo=tobetter branch=odroid
```  