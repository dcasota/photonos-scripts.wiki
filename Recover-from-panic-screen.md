During some Ph5 make builds a panic screen happened after a reboot.

<img width="650" height="370" alt="image" src="https://github.com/user-attachments/assets/df6ce059-a741-47a1-b243-901c07b5e829" /><img width="650" height="342" alt="image" src="https://github.com/user-attachments/assets/4caaa404-1aa3-4fb8-8e1b-303db619fd5b" />

Here a recipe to process:
- Boot from a Photon OS install iso.
- switch to tty2 and log-in with root
- Phase 1: execute the following commands. Assuming /dev/sda3 is the boot and root partition.
  ```
  fsck -f /dev/sda3
  mkdir /mnt2
  mount /dev/sda3 /mnt2
  mount --bind /dev /mnt2/dev
  mount --bind /proc /mnt2/proc
  mount --bind /sys /mnt2/sys
  mount --bind /run /mnt2/run
  chroot /mnt2 /bin/bash
  ```
- Phase 2: execute now the following commands.
  ```
  tdnf install grub2-pc
  tdnf update -y
  dracut -f --regenerate-all
  grub2-mkconfig -o /boot/grub/grub.cfg
  exit
  ```
- Phase 3: execute now the following commands.
  ```
  cd /
  umount  /mnt2/{dev,proc,sys,run}
  umount /mnt2
  reboot -f
  ```

With this, the recover should have been processed.


