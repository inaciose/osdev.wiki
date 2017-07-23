# u-boot
<pre>
git clone git://git.denx.de/u-boot.git u-boot/
cd u-boot
make distclean
make Bananapi_config
make all
</pre>

# prepare boot partition
<pre>
mkfs.vfat /dev/sda1
dd if=/dev/zero of=/dev/sda bs=1k count=1023 seek=1
dd if=u-boot-sunxi-with-spl.bin of=/dev/sda bs=1024 seek=8
</pre>

# mount boot partition
<pre>
mkdir mnt
mount /dev/sda1 mnt

#copy binary
cp examples/standalone/hello_world.bin mnt
vi mnt/boot.cmd
</pre>

fatload mmc 0 0x42000000 hello_world.bin
go 0x42000000

<pre>
mkimage -C none -A arm -T script -d mnt/boot.cmd mnt/boot.scr

# mount boot partition
umount mnt
rmdir mnt
</pre>

# using *. img files 
If we use image files we must prepare the image file and change the boot.cmd command.
<pre>
mkimage -A arm -O u-boot -T standalone -C none -a 42000000 -n “Hello World” -d examples/standalone/hello_world.bin examples/standalone/hello_world.img

#copy binary
cp examples/standalone/hello_world.img mnt

vi mnt/boot.cmd
</pre>

fatload mmc 0 0x42000000 hello_world.img
bootm 0x42000000

...

- http://www.denx.de/wiki/DULG/WebHome
- http://www.denx.de/wiki/view/DULG/UBootStandalone

