Hello World

To do an hello world in bare metal code we need to output some characters to something... on bare metal the simple device available to code for is the serial uart.

In this sample we do some code to allow input/output on uart serial port. The uart is available at an address range that is defined in base and offset values. See the source code for values used on Raspberry Pi chip.

### source

https://github.com/inaciose/osdev/tree/master/samples/raspi/

### build
<pre>
arm-none-eabi-gcc -mcpu=arm1176jzf-s -fpic -ffreestanding -c boot.S -o boot.o
arm-none-eabi-gcc -mcpu=arm1176jzf-s -fpic -ffreestanding -std=gnu99 -c kernel.c -o kernel.o -O2 -Wall -Wextra
arm-none-eabi-gcc -T linker.ld -o myos.elf -ffreestanding -O2 -nostdlib boot.o kernel.o
arm-none-eabi-objcopy myos.elf -O binary myos.bin
</pre>

### running on qemu

qemu-system-arm -m 256 -M raspi2 -serial stdio -kernel kernel.elf

### more info

This code its a copy from the following tutorial### ### : http://wiki.osdev.org/ARM_RaspberryPi_Tutorial_C