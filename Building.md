To build FrostByte from source

You need the following things:

- Would suggest having a POSIX-compliant unix-like operating system to build

- GNU make (BSD make will not work)

- An x86 cross compiler (i386-elf-gcc or i686-elf-gcc is recomended)

- An assembler (NASM is used in the Makefile.)

- GNU xorriso (for creating the ISO)

- Standard grub utils (grub-mkrescue is used in building)

- Git (optional, only if you want to copy source code from CLI)

You can download all of them from your distributions/OS package manager

or build them from source

If you have all the dependencies you can move forward.

# Building

First, you should copy the source code

To do that you can either clone my repository (papaj2139/FrostByteOS) OR the original repo from Harry (FrostByte-OS/FrostByteOS)

My repository contains most bleeding-edge stuff but VERY usually buggy and/or not working

Original repo contains stable code.

to clone my repo:
```bash
git clone https://github.com/papaj2139/FrostByteOS.git
```

to clone stable repo:
```bash
git clone https://github.com/FrostByte-OS/FrostByteOS
```

It will create a new directory 'FrostByteOS' in your current working directory with the source code

Then you can proceed to compile,
So run 
```bash
make
```
OR if you're on a system where GNU utilities are not used by default
you have to explicitly type
```bash
gmake
```
Now it will compile all of the code 
And create a file 'kernel.elf' and 'frostbyte.iso' (you only care about the .iso),
Then you can run 
```bash
make run
```
to run the OS using qemu