**_Did not go as planned but Ubuntu is running on the laptop.... Windows will not boot_**

**Instructions:** https://opensource.com/article/18/5/dual-boot-linux#Ubuntu

**Notes:** 

General Process:
1. Download Ubuntu on computer **Ubuntu Download:** https://releases.ubuntu.com/18.04.5/?_ga=2.119812296.1779939009.1604969066-236274287.1604969066
2. Download Etcher or Rufus **Rufus Download:** https://rufus.ie/
3. Flash **Instructions:** https://ubuntu.com/tutorials/create-a-usb-stick-on-windows#1-overview (flash from file - for Etcher) ISO image of Ubuntu 18.04 to empty flash drive -> **Go into the files on the flash drive.... go to the EFI folder.... then to BOOT folder.... and then change or make a copy of "grub64" to "mmx64"**
4. Restart system
5. Change system setup settings -> **1. Turn off secure boot 2. boot sequence should be UEFI 3. Enable UEFI Network Stack 4. RAID settings**
6. Boot from USB (press F12 multiple times until the Boot setup menu comes up.... will give you your options of where to boot from.... Windows Manager or USB)
7. Install Ubuntu