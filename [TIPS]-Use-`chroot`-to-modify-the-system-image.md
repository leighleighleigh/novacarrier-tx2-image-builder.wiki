# Tips for using `chroot`
You can `chroot`, or **ch**ange **root**, into another linux root filesystem in order to make modifications to it - as if you were running it natively! (kinda)!
Most usefully, it will change where `/` points - meaning `apt` can be used to install packages inside of the rootfs folder.

Assuming you have already run `setup.sh` and `build.sh` to completion, you may perform the following operations to enter a chroot environment of JetPack 4.6.1.

```bash
# Navigate to the directory containing the 'rootfs' folder
cd ./local/Linux_for_Tegra/

# !!! ENTER CHROOT !!!
sudo chroot ./rootfs/

# To prevent some cryptic errors related to /dev/null and /dev/random, we need to perform some cryptic incantations.
rm /dev/null
mknod /dev/null c 1 3
mknod /dev/random c 1 8
mknod /dev/urandom c 1 9
chmod 666 /dev/random
chmod 666 /dev/urandom
chmod 666 /dev/null

# To fix DNS, let's add a DNS resolver address
echo "nameserver 8.8.8.8" > /etc/resolv.conf 

# !!! EXIT CHROOT !!!
exit

# We will now mount-bind /tmp so that we can perform apt operations
# THIS IS MOUNTING YOUR REAL LINUX SYSTEM INSIDE OF THE CHROOT
# SO BE CAREFUL IN THERE, AS IT CAN SCREW UP YOUR REAL SYSTEM FROM HERE ON
sudo mount -t none -o bind /tmp rootfs/tmp
sudo mount -t proc /proc rootfs/proc
sudo mount --rbind /sys rootfs/sys
sudo mount --rbind /dev rootfs/dev

# !!! RE-ENTER THE CHROOT !!!
sudo chroot ./rootfs/


### Now you can do whatever you like!
apt-get update

# If apt didn't work, you need to fix up the sources list to specify the 't186' board
vim /etc/apt/sources.list.d/nvidia-l4t-apt-source.list 

# Change <SOC> to t186
:s/<SOC>/t186/g
:wq

# Enjoy :)
```