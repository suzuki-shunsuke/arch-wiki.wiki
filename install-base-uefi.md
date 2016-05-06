# ベースシステムのインストール(UEFI)

* /dev/sda1: bootパーティション
* /dev/sda2: rootパーティション
* UEFI

```
# efivar -l
# ping -c 3 www.google.com
# ping -c 3 8.8.8.8

# parted /dev/sda
(parted) mklabel gpt
(parted) mkpart ESP fat32 1MiB 513MiB
(parted) set 1 boot on
(parted) mkpart primary ext4 513MiB 100%

# mkfs.vfat -F32 /dev/sda1
# mkfs.ext4 /dev/sda2

# mount /dev/sda2 /mnt
# mkdir /mnt/boot
# mount /dev/sda1 /mnt/boot

# vi /etc/pacman.d/mirrorlist

# pacstrap -i /mnt base base-devel

# genfstab -U /mnt >> /mnt/etc/fstab
# cat /mnt/etc/fstab  # rootは1, bootは2

# arch-chroot /mnt /bin/bash

# pacman -S NetworkManager

# passwd

# pacman -S intel-ucode

# pacman -S dosfstools
# bootctl --path=/boot install
# vi /boot/loader/entries/arch.conf
# vi /boot/loader/loader.conf

# exit
# reboot
```

/boot/loader/entries/arch.conf

```
title          Arch Linux
linux          /vmlinuz-linux
initrd         /initramfs-linux.img
options        root=/dev/sdaX rw
```

/boot/loader/loader.conf

```
default  arch
timeout  0
```

