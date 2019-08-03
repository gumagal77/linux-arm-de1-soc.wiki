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

3.1. Create a partition for the bootloader:

```
Command (m for help): n
Partition type
   p   primary (0 primary, 0 extended, 4 free)
   e   extended (container for logical partitions)
Select (default p): p
Partition number (1-4, default 1): 3
First sector (2048-14680063, default 2048): 
Last sector, +sectors or +size{K,M,G,T,P} (2048-14680063, default 14680063): +1M
```

3.2. Create a partition fot the the boot files

```
Command (m for help): n
Partition type
   p   primary (1 primary, 0 extended, 3 free)
   e   extended (container for logical partitions)
Select (default p): p
Partition number (1,2,4, default 1): 
First sector (4096-14680063, default 4096): 
Last sector, +sectors or +size{K,M,G,T,P} (4096-14680063, default 14680063): +100M
```

3.3. Create a parition for the root file system:

```
Command (m for help): n
Partition type
   p   primary (2 primary, 0 extended, 2 free)
   e   extended (container for logical partitions)
Select (default p): p
Partition number (2,4, default 2): 
First sector (208896-14680063, default 208896): 
Last sector, +sectors or +size{K,M,G,T,P} (208896-14680063, default 14680063): 
```

3.4. Change the preloader partition type to unknown:

```
Command (m for help): t
Partition number (1-3, default 3): 3
Hex code (type L to list all codes): a2
```

3.5. Change the boot files partition type to FAT:

```
Command (m for help): t
Partition number (1-3, default 3): 1
Hex code (type L to list all codes): b
```

3.6. Save and quit

```
Command (m for help): w
```

4. Use partprobe to inform the kernel the partition table was modified

```
sudo partprobe /dev/loop{X}
```

5. Create the file system for the boot partition

```
sudo mkfs -t vfat /dev/loop{X}p1
```

6. Create the file system for the root

```
sudo mkfs.ext4 /dev/loop{X}p2
```

7. Record the preloader to its partition

```
sudo dd if=preloader/preloader-mkpimage.bin of=/dev/loop{X}p3 bs=64k seek=0
```

# ROOT FILESYSTEM

1. Download Ubuntu base
2. Mount the SD card ext4 partition
3. Untar the ubuntu base
4. Mount the system directories
5. chroot
6. Install packages

# KERNEL

1. Clone the repository

```
git clone https://github.com/altera-opensource/linux-socfpga.git linux-socfpga
cd linux-socfpga
```

2. Chage to the last branch (socfpga-5.1 when this was written)

```
git checkout socfpga-5.1
```

3. Set environment variables

```
export ARCH=arm
export CROSS_COMPILE=arm-linux-gnueabihf-
```

4. Apply the defaults for our architecture

```
make socfpga_defconfig
```

5. Enter the configuration menu

```
make menuconfig
```
And make the following changes:

- `General setup`:
    - uncheck `Automatically append version information to the version string`
- `Boot options`:
    - check `enable UEFI runtime support`
- check `Enable the block layer`:
    - check `Support for large (2TB+) block devices and files`
- `Device Drivers`:
    - check <*> `FPGA Configuration Framework`
        - check <*> `Altera Arria-V/Cyclone-V/Stratix-V CvP FPGA Manager` 
- `File systems`:
    - check <*> `The Extended 4 (ext4) filesystem`

6. Compile kernel image

```
make LOCALVERSION= zImage -j8
```

7. Compile loadable molues

```
make modules LOCALVERSION=
```

8. Install modules to the rootfs for the system

```
sudo make modules_install ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- INSTALL_MOD_PATH={/path/to/rootfs}
```

OBS: see the [Card Partitioning](#card-partitioning) section to find the rootfs.

# FINALIZING

1. Umount system directories
2. Umount rootfs image
3. Umount SD image
4. Write image to the actual SD card