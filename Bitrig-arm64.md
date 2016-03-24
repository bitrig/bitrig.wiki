# Bitrig/arm64 (ARMv8 (AARCH64))

At the moment Bitrig/arm64 runs in qemu in single CPU mode. 

Bitrig/arm64 (arm64.my.domain) (console)

login: root
Password:
Bitrig 1.0-current (GENERIC) #3: Tue Jan 12 22:01:44 EST 2016

Welcome to Bitrig.

# ls
.Xdefaults .cshrc     .forward   .login     .profile
#
     




                                                                                                           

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