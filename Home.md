Welcome to the linux-arm-de1-soc wiki!

# PRELOADER

# BOOTLOADER

# CARD PARTITIONING

1. Create a disk image for the SD card:

``sudo dd if=/dev/zero of=sdcard.img bs=512M count=14``

2. Open it as a loopback device. The output of the following command indicates the corresponding loopback device:

``sudo losetup --show -f sdcard.img``

3. Enter in fdisk utility:

``sudo fdisk /dev/loop{X}``

# BUILDROOT