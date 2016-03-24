# Bitrig/arm64 (ARMv8 (AARCH64))

At the moment Bitrig/arm64 runs in qemu in single CPU mode. 

`Copyright (c) 1982, 1986, 1989, 1991, 1993
        The Regents of the University of California.  All rights reserved.
Copyright (c) 1995-2015 OpenBSD. All rights reserved.  http://www.OpenBSD.org
Copyright (c) 2012-2015 Bitrig. All rights reserved.  http://www.bitrig.org

Bitrig 1.0-current (GENERIC) #3: Tue Jan 12 22:01:44 EST 2016
    root@speedy.dalerahn.com:/usr/src/sys/arch/arm64/compile/GENERIC
    drahn_arm64:5f21bd968b0674459aad1937394f153067e2f560
real mem  = 1073741824 (1024MB)
avail mem = 1021370368 (974MB)
warning: no entropy supplied by boot loader
mainbus0 at root
fdt0 at mainbus0: linux,dummy-virt compatible
ampintc0 at fdt0 nirq 160
clkfr0 at fdt0
agtimer0 at fdt0: tick rate 62500 KHz
pl0110 at fdt0 console
virtio0 at fdt0: Virtio Unknown (0) Device
virtio1 at fdt0: Virtio Unknown (0) Device
virtio2 at fdt0: Virtio Unknown (0) Device
virtio3 at fdt0: Virtio Unknown (0) Device
virtio4 at fdt0: Virtio Unknown (0) Device
virtio5 at fdt0: Virtio Unknown (0) Device
virtio6 at fdt0: Virtio Unknown (0) Device
virtio7 at fdt0: Virtio Unknown (0) Device
virtio8 at fdt0: Virtio Unknown (0) Device
virtio9 at fdt0: Virtio Unknown (0) Device
virtio10 at fdt0: Virtio Unknown (0) Device
virtio11 at fdt0: Virtio Unknown (0) Device
virtio12 at fdt0: Virtio Unknown (0) Device
virtio13 at fdt0: Virtio Unknown (0) Device
virtio14 at fdt0: Virtio Unknown (0) Device
virtio15 at fdt0: Virtio Unknown (0) Device
virtio16 at fdt0: Virtio Unknown (0) Device
virtio17 at fdt0: Virtio Unknown (0) Device
virtio18 at fdt0: Virtio Unknown (0) Device
virtio19 at fdt0: Virtio Unknown (0) Device
virtio20 at fdt0: Virtio Unknown (0) Device
virtio21 at fdt0: Virtio Unknown (0) Device
virtio22 at fdt0: Virtio Unknown (0) Device
virtio23 at fdt0: Virtio Unknown (0) Device
virtio24 at fdt0: Virtio Unknown (0) Device
virtio25 at fdt0: Virtio Unknown (0) Device
virtio26 at fdt0: Virtio Unknown (0) Device
virtio27 at fdt0: Virtio Unknown (0) Device
virtio28 at fdt0: Virtio Unknown (0) Device
virtio29 at fdt0: Virtio Unknown (0) Device
virtio30 at fdt0: Virtio Block Device`
                                                                                                       1,1           

If you want to help with its development either by testing the already existing binaries or by contributing code please follow the instructions below

## Sets location

Statically (for now) pre-compiled sets from drahn@ you can follow the procedure below. 

http://www.dalerahn.com/~drahn/bitrig/arm64/20160112/

## Source code branch location

https://github.com/bitrig/bitrig/tree/drahn_arm64

## Booting Bitrig/arm64 in qemu

qemu must be run on Bitrig/amd64

### to boot ramdisk

`qemu-system-aarch64 -nographic  -M virt  -s  -cpu cortex-a57  -m 1024M  -kernel bsdrd.umg  -machine type=virt  -smp 1  -netdev user,id=mynet0  -device virtio-net-device,mac=00:50:da:1e:6b:ab,netdev=mynet0  -drive file=disk-img.raw,id=myblk0  -device virtio-blk-device,drive=myblk0  -snapshot -append tmpfsrd0a:/bsd`

### to boot normal kernel (after installation)

`qemu-system-aarch64 -nographic  -M virt  -s  -cpu cortex-a57  -m 1024M  -kernel bsd.umg  -machine type=virt  -smp 1  -netdev user,id=mynet0  -device virtio-net-device,mac=00:50:da:1e:6b:ab,netdev=mynet0  -drive file=disk-img.raw,id=myblk0  -device virtio-blk-device,drive=myblk0  -snapshot -append sd0a:/bsd`

## Setting up the disk for qemu

to set up disk use qemu-img:

`qemu-img create -f qcow2 disk-img.raw 4G`

NOTE: this uses snapshot and the kernel does not reboot cleanly yet so it is necessary to stop the simulator to the qemu prompt and then run 'commit myblk0' to save the disk contents.

## Escaping to qemu prompt

To get the qemu prompt type '^Ac'

## GDB support

TBD