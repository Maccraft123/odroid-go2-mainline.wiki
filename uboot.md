# Das U-Boot bootloader

It should work with aarch64-linux-gnu cross compiling toolchain

You HAVE to add 64-bit BL31 arm trusted firmware

PX30 and RK3326 are almost the same SoC

UART debug port is ttyS2

Flashing:

```
dd if=idbloader.img of=/dev/target bs=512 seek=64
dd if=u-boot.itb of=/dev/target bs=512 seek=512
```

To boot you have to press "recovery" button

- Display support is missing
- u-boot-rockchip.bin doesn't work
