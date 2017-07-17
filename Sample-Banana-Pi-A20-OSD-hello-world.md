# # Sample Banana Pi A20 OSD hello world 

Hello World

To do an hello world in bare metal code we need to output some characters to something... on bare metal the simple device available to code for is the serial uart.

In this sample we do some code to allow input/output on uart serial port. The uart is available at an address range that is defined in base and offset values. See the source code for 16550 values used on allwinner A20.

### ### source
https://github.com/inaciose/osdev/tree/master/samples/bpi/osd/01-hello

### ### build
<pre>
arm-none-eabi-gcc -fpic -ffreestanding -c boot.S -o boot.o
arm-none-eabi-gcc -fpic -ffreestanding -std=gnu99 -c kernel.c -o kernel.o -O2 -Wall -Wextra
arm-none-eabi-gcc -T linker.ld -o myos.elf -ffreestanding -O2 -nostdlib boot.o kernel.o
arm-none-eabi-objcopy myos.elf -O binary myos.bin
</pre>

Building in banana pi we can skip the -mcpu=

### ### more info
This code its recoded to banana pi from the following tutorial: http://wiki.osdev.org/ARM_RaspberryPi_Tutorial_C