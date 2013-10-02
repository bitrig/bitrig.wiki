After long hesitation, I went ahead and bought a macbook pro to replace my 5
year old Dell E6500 laptop.  This decision did not come lightly; over the
years I have come up with the perfect setup.  But laptop was getting really old
and I am deeply in love with retina.  What needs to be said is that I use my
laptop exclusively for all computer things work and life related.  But, I took
the plunge and have found a very useful setup.

I recommend reading the entire document before you begin.  There are a lot of
subtle gotchas along the way.

My goals were as follows in order of importance:
* Native Bitrig installation
* Native retina resolution in X (this means buy a machine with Intel graphics and not the NVIDIA garbage!)
* Encrypted /home on bitrig
* Fully encrypted OSX partition
* Virtual machine that runs the native Bitrig image when in OSX

All these goals seperately are pretty simple; however the combo proved to be a
bit more complicated.  The guiding doc for this became jcs' outstanding guide
(https://gist.github.com/jcs/5573685) and lots of googling + good ol' farting around.

## Pre requisites:
Install OSX on a single partition.  This is important because bootcamp
Assistant will only run in this particular configuration.  If you do have
multiple partitions, which is fine, realize that Bootcamp Assistant is going to
slice up the boot partition that contains OSX.  Make sure that FileVault2 is
DISABLED and that the drive is fully decrypted before starting the process.

* You are going to need a Windows 7 X64 dvd or iso during the process.  I tried
  several times skipping the windows step but I always ended up with an
  unbootable Bitrig partition.  I am nearly sure this can be worked around
  however I did not find the magic incantation.
* You'll also need a USB stick that'll fit the Windows image, I used an 8GB
  stick.
* USB WiFi stick since the Broadcomm card won't work.
* Bootable Bitrig media.  I used a USB CD player with the cd01.iso image.
* gdisk from http://www.rodsbooks.com/gdisk

## Step 1:
Boot the machine in Recovery Mode (press and hold command-r when the machine
chimes).  Launch Disk Utility and verify/repair the disk you intend to install
on.  This may sound silly but might save you a couple of reboots.

## Step 2:
Bootcamp Assistant at this point will generate a bootable Windows USB stick.
Just wait this step out.  Run the Bootcamp Assistant and slice the disk however
way you like.  I split my disk in half.  Reboot machine when prompted while
leaving the USB stick in there.

## Step 3:
Format the BOOTCAMP partition and install Windows as normal.  I let this go all
the way to see how Windows looks on retina.  It wasn't very good 

## Step 4:
Test the current dual boot setup by rebooting and press and hold the option key
when the machine chimes.  At this point Windows and OSX should show up as boot
options and you can select whichever one you want.  Do boot both OS' to make
sure we are in good shape.

## Step 5:
This is the step where we install Bitrig over the Windows partition.  Grab
bootable media of sorts, I burned the cd01.iso to a CD and attached a USB CD
player to my machine.  Some people have said to have gotten this to work using
a product called isostick from http://isostick.com.

Reboot and hold the option key at the chime and select the Bitrig installation
media.

The installation of Bitrig is normal with one big but.  During the fdisk part
of the installation DO NOT select the entire disk for Bitrig.  The trick is to
enter fdisk and changing the NTFS partition to the Bitrig/OpenBSD type.  To
change the type enter fdisk and type p to print the entire partition table.
Then type e <NTFS partition number>.  Change the type to A6 and do NOT change
anything else!  Write the changes and exit fdisk.

At this point the Bitrig installation script will get to disklabel.  This step
is mostly religious and I won't get into it.  Just make sure you do NOT
overwrite/touch existing partitions.  Note that I created a softraid partition
during this step for /home.  This step is obviously optional.

Finish the installation as normal and reboot.  This should take you back to a
happy Bitrig installation.  I also rebooted back into OSX to make sure
everything is still happy and step 6 also is an OSX step.

## Step 6:
Boot into OSX and in the system settings enable FileVault2.  This step will
require a reboot and note that the Bitrig installation seems to disappear
during this stage.  This is normal!  Reboot the machine and let the encryption
process complete.

Once the encryption is complete launch Terminal and run:

```
sudo gdisk /dev/disk0
```

Type your password followed by p<enter>.  This should print the partition
table.  The one we are interested in is the Bitrig one.  This is most likely
type FFFF.  The ones to ignore are the EFI partition (type EF00), the OSX
partition (type AF05) and the recovery partition (type AB00).  Write down these
partitions numbers as you will need them.

Change the partition type using t<enter> followed by the Bitrig partition
number.  At this point we change the partition code to 0700.  Hit r<enter>
followed by h<enter>.  Ignore the warnings!  The question asked here is to
select what partitions you want to operate on.  Select the numbers of all real
partitions ignoring the EFI one.  In my case I entered "2 3 4" (without the
quotes).  When asked if you want to add the EFI partition reply with y.

At this point the tool will ask you to change partition info and accept all
defaults for the non Bitrig partitions (answer n to the make bootable
question).  Once you get to the Bitrig partition change the type to A6 and
answer y to the bootable question.

Here is how my partition table ended up looking:

```
Number  Start (sector)    End (sector)  Size       Code  Name
   1              40          409639   200.0 MiB   EF00  EFI System Partition
   2          409640       487554231   232.3 GiB   AF05  OSX
   3       487554232       488823775   619.9 MiB   AB00  Recovery HD
   4       488824832       977104895   232.8 GiB   0700  BOOTCAMP
```

If this all looks good then hit w<enter> to write the new partition table and
quit the app.

At this point you should be able to boot Bitrig and OSX using the by now
familiar process of holding down the option key when the machine chimes during
POST.  Do note that I had to run the gdisk step twice, for some reason it did
not take the first time around.

If you want to boot Bitrig by default type this command in Terminal:

```
sudo /usr/sbin/bless --device /dev/disk0s4 --setBoot --legacy
```

Note that my Bitrig partition is 4, hence the s4 part of the previous command!

## Bonus step:
Making this all work in VMware Fusion.
For some reason Fusion GUI does not allow the selection of partitions for its
virtual disks.  This is silly and there are command line tools for this.  So
create a new virtual machine (I used type "Other 64 bit") and select SCSI for
your disk.  For now just create the default disk.  Finish the installation of
the VM normally.

Find the directory where your VM was created.  In my case it was:
`/Users/marco/Documents/Virtual Machines.localized/Bitrig.vmwarevm`

You'll see a bunch of "Virtual Disk" files, we'll kill those shortly.  First we
need to create a virtual disk that is backed by a real partition.
Here is the example command I ran:

```
/Applications/VMware\ Fusion.app/Contents/Library/vmware-rawdiskCreator create /dev/disk0 4 disk lsilogic
```

The command help is as follows:

```
vmware-rawdiskCreator create <diskDev> <partNums> <virtDiskPath> <adapterType>
```

Note how I plugged 4 in there since that is my Bitrig partition.

Edit the .vmx file to change the disk name to the newly created vdsk.  Here is
the diff on my machine:
```
--- Bitrig.vmx.save     2013-09-30 14:08:11.000000000 -0500
+++ Bitrig.vmx  2013-10-01 11:36:23.000000000 -0500
@@ -7,7 +7,7 @@ sata0.present = "TRUE"
 memsize = "4096"
 mem.hotadd = "TRUE"
 scsi0:0.present = "TRUE"
-scsi0:0.fileName = "Virtual Disk.vmdk"
+scsi0:0.fileName = "disk.vmdk"
 sata0:1.present = "TRUE"
 sata0:1.autodetect = "TRUE"
 sata0:1.deviceType = "cdrom-raw"
```

 At this point you can start the VM and it should boot into Bitrig.
## Mandatory dmesg pr0n:
**Native**

```
Bitrig 0.1-current (GENERIC.MP) #0: Tue Oct  1 07:51:37 CDT 2013
    marco@mac64.peereboom.us:/usr/src/sys/arch/amd64/compile/GENERIC.MP
    master:ac61e86719f4e1aa3c487445daa183d1f4c80b19
RTC BIOS diagnostic error ff<clock_battery,ROM_cksum,config_unit,memory_size,fixed_disk,invalid_time>
real mem = 8442159104 (8051MB)
avail mem = 8209367040 (7829MB)
mainbus0 at root
bios0 at mainbus0: SMBIOS rev. 2.4 @ 0xe0000 (55 entries)
bios0: vendor Apple Inc. version "MBP102.88Z.0106.B03.1211161133" date 11/16/2012
bios0: Apple Inc. MacBookPro10,2
acpi0 at bios0: rev 2
acpi0: sleep states S0 S3 S4 S5
acpi0: tables DSDT FACP HPET APIC SBST ECDT SSDT SSDT SSDT SSDT SSDT SSDT SSDT SSDT SSDT SSDT SSDT SSDT DMAR MCFG
acpi0: wakeup devices P0P2(S3) PEG1(S3) PEG2(S3) EC__(S3) GMUX(S3) HDEF(S3) RP01(S3) SDXC(S3) RP02(S3) ARPT(S3) RP03(S3) EHC1(S3) EHC2(S3) XHC1(S3) ADP1(S3) LID0(S3)
acpitimer0 at acpi0: 3579545 Hz, 24 bits
acpihpet0 at acpi0: 14318179 Hz
acpimadt0 at acpi0 addr 0xfee00000: PC-AT compat
cpu0 at mainbus0: apid 0 (boot processor)
cpu0: Intel(R) Core(TM) i7-3540M CPU @ 3.00GHz, 2993.52 MHz
cpu0: FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,APIC,SEP,MTRR,PGE,MCA,CMOV,PAT,PSE36,CFLUSH,DS,ACPI,MMX,FXSR,SSE,SSE2,SS,HTT,TM,PBE,SSE3,PCLMUL,DTES64,MWAIT,DS-CPL,VMX,SMX,EST,TM2,SSSE3,CX16,xTPR,PDCM,PCID,SSE4.1,SSE4.2,x2APIC,POPCNT,DEADLINE,AES,XSAVE,AVX,F16C,RDRAND,NXE,LONG,LAHF,PERF,ITSC,FSGSBASE,SMEP,ERMS
cpu0: 256KB 64b/line 8-way L2 cache
cpu0: smt 0, core 0, package 0
cpu0: apic clock running at 99MHz
cpu1 at mainbus0: apid 2 (application processor)
cpu1: Intel(R) Core(TM) i7-3540M CPU @ 3.00GHz, 2993.20 MHz
cpu1: FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,APIC,SEP,MTRR,PGE,MCA,CMOV,PAT,PSE36,CFLUSH,DS,ACPI,MMX,FXSR,SSE,SSE2,SS,HTT,TM,PBE,SSE3,PCLMUL,DTES64,MWAIT,DS-CPL,VMX,SMX,EST,TM2,SSSE3,CX16,xTPR,PDCM,PCID,SSE4.1,SSE4.2,x2APIC,POPCNT,DEADLINE,AES,XSAVE,AVX,F16C,RDRAND,NXE,LONG,LAHF,PERF,ITSC,FSGSBASE,SMEP,ERMS
cpu1: 256KB 64b/line 8-way L2 cache
cpu1: smt 0, core 1, package 0
cpu2 at mainbus0: apid 1 (application processor)
cpu2: Intel(R) Core(TM) i7-3540M CPU @ 3.00GHz, 2993.20 MHz
cpu2: FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,APIC,SEP,MTRR,PGE,MCA,CMOV,PAT,PSE36,CFLUSH,DS,ACPI,MMX,FXSR,SSE,SSE2,SS,HTT,TM,PBE,SSE3,PCLMUL,DTES64,MWAIT,DS-CPL,VMX,SMX,EST,TM2,SSSE3,CX16,xTPR,PDCM,PCID,SSE4.1,SSE4.2,x2APIC,POPCNT,DEADLINE,AES,XSAVE,AVX,F16C,RDRAND,NXE,LONG,LAHF,PERF,ITSC,FSGSBASE,SMEP,ERMS
cpu2: 256KB 64b/line 8-way L2 cache
cpu2: smt 1, core 0, package 0
cpu3 at mainbus0: apid 3 (application processor)
cpu3: Intel(R) Core(TM) i7-3540M CPU @ 3.00GHz, 2993.20 MHz
cpu3: FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,APIC,SEP,MTRR,PGE,MCA,CMOV,PAT,PSE36,CFLUSH,DS,ACPI,MMX,FXSR,SSE,SSE2,SS,HTT,TM,PBE,SSE3,PCLMUL,DTES64,MWAIT,DS-CPL,VMX,SMX,EST,TM2,SSSE3,CX16,xTPR,PDCM,PCID,SSE4.1,SSE4.2,x2APIC,POPCNT,DEADLINE,AES,XSAVE,AVX,F16C,RDRAND,NXE,LONG,LAHF,PERF,ITSC,FSGSBASE,SMEP,ERMS
cpu3: 256KB 64b/line 8-way L2 cache
cpu3: smt 1, core 1, package 0
ioapic0 at mainbus0: apid 2 pa 0xfec00000, version 20, 24 pins
ioapic0: misconfigured as apic 0, remapped to apid 2
acpiec0 at acpi0
acpimcfg0 at acpi0 addr 0xe0000000, bus 0-154
acpiprt0 at acpi0: bus 0 (PCI0)
acpiprt1 at acpi0: bus 1 (P0P2)
acpiprt2 at acpi0: bus 4 (PEG1)
acpiprt3 at acpi0: bus -1 (PEG2)
acpiprt4 at acpi0: bus 2 (RP01)
acpiprt5 at acpi0: bus 3 (RP02)
acpiprt6 at acpi0: bus -1 (RP03)
acpicpu0 at acpi0: C3, C1, PSS
acpicpu1 at acpi0: C3, C1, PSS
acpicpu2 at acpi0: C3, C1, PSS
acpicpu3 at acpi0: C3, C1, PSS
acpibat0 at acpi0: BAT0 model "3545797981023400290" type 3545797981528607052 oem "3545797981528673619"
acpiac0 at acpi0: AC unit online
acpibtn0 at acpi0: LID0
acpibtn1 at acpi0: PWRB
acpibtn2 at acpi0: SLPB
acpivideo0 at acpi0: IGPU
acpivout0 at acpivideo0: DD02
cpu0: Enhanced SpeedStep 2993 MHz: speeds: 3001, 3000, 2800, 2500, 2300, 2100, 1900, 1600, 1400, 1200 MHz
memory map conflict 0xe00f8000/0x1000
memory map conflict 0xfed1c000/0x4000
memory map conflict 0xffe70000/0x30000
pci0 at mainbus0 bus 0
pchb0 at pci0 dev 0 function 0 "Intel Core 3G Host" rev 0x09
ppb0 at pci0 dev 1 function 0 "Intel Xeon E3-1200v2 PCIE" rev 0x09: msi
pci1 at ppb0 bus 1
ppb1 at pci0 dev 1 function 1 "Intel Xeon E3-1200v2 PCIE" rev 0x09: msi
pci2 at ppb1 bus 4
ppb2 at pci2 dev 0 function 0 vendor "Intel", unknown product 0x1547 rev 0x03
pci3 at ppb2 bus 5
ppb3 at pci3 dev 0 function 0 vendor "Intel", unknown product 0x1547 rev 0x03: msi
pci4 at ppb3 bus 6
vendor "Intel", unknown product 0x1547 (class system subclass miscellaneous, rev 0x03) at pci4 dev 0 function 0 not configured
ppb4 at pci3 dev 3 function 0 vendor "Intel", unknown product 0x1547 rev 0x03: msi
pci5 at ppb4 bus 7
ppb5 at pci3 dev 4 function 0 vendor "Intel", unknown product 0x1547 rev 0x03: msi
pci6 at ppb5 bus 56
ppb6 at pci3 dev 5 function 0 vendor "Intel", unknown product 0x1547 rev 0x03: msi
pci7 at ppb6 bus 105
ppb7 at pci3 dev 6 function 0 vendor "Intel", unknown product 0x1547 rev 0x03: msi
pci8 at ppb7 bus 106
vga1 at pci0 dev 2 function 0 "Intel HD Graphics 4000" rev 0x09
intagp0 at vga1
agp0 at intagp0: aperture at 0x90000000, size 0x10000000
inteldrm0 at vga1
drm0 at inteldrm0
inteldrm0: 2560x1600
wsdisplay0 at vga1 mux 1: console (std, vt100 emulation)
wsdisplay0: screen 1-5 added (std, vt100 emulation)
"Intel 7 Series xHCI" rev 0x04 at pci0 dev 20 function 0 not configured
"Intel 7 Series MEI" rev 0x04 at pci0 dev 22 function 0 not configured
ehci0 at pci0 dev 26 function 0 "Intel 7 Series USB" rev 0x04: apic 2 int 23
usb0 at ehci0: USB revision 2.0
uhub0 at usb0 "Intel EHCI root hub" rev 2.00/1.00 addr 1
azalia0 at pci0 dev 27 function 0 "Intel 7 Series HD Audio" rev 0x04: msi
azalia0: codecs: Cirrus Logic CS4206, Intel/0x2806, using Cirrus Logic CS4206
audio0 at azalia0
ppb8 at pci0 dev 28 function 0 "Intel 7 Series PCIE" rev 0xc4: msi
pci9 at ppb8 bus 2
vendor "Broadcom", unknown product 0x16a3 (class network subclass ethernet, rev 0x21) at pci9 dev 0 function 0 not configured
sdhc0 at pci9 dev 0 function 1 "Broadcom SD Host Controller" rev 0x21: apic 2 int 17
sdhc0 at 0x10: can't map registers
ppb9 at pci0 dev 28 function 1 "Intel 7 Series PCIE" rev 0xc4: msi
pci10 at ppb9 bus 3
vendor "Broadcom", unknown product 0x4331 (class network subclass miscellaneous, rev 0x02) at pci10 dev 0 function 0 not configured
ehci1 at pci0 dev 29 function 0 "Intel 7 Series USB" rev 0x04: apic 2 int 22
usb1 at ehci1: USB revision 2.0
uhub1 at usb1 "Intel EHCI root hub" rev 2.00/1.00 addr 1
pcib0 at pci0 dev 31 function 0 vendor "Intel", unknown product 0x1e56 rev 0x04
ahci0 at pci0 dev 31 function 2 "Intel 7 Series AHCI" rev 0x04: msi, AHCI 1.3
scsibus0 at ahci0: 32 targets
sd0 at scsibus0 targ 0 lun 0: <ATA, APPLE SSD SD512E, 1027> SCSI3 0/direct fixed naa.5001b44a17e2b25e
sd0: 477102MB, 512 bytes/sector, 977105060 sectors
ichiic0 at pci0 dev 31 function 3 "Intel 7 Series SMBus" rev 0x04: apic 2 int 18
iic0 at ichiic0
iic0: addr 0x2c 03=fc 05=70 71=06 72=80 86=86 90=31 91=26 92=26 93=3f 94=5a 95=8c 96=7e 97=85 98=bf 9f=7c a0=7f a1=b5 a2=bf a3=7b a4=68 a5=6f a6=64 a7=2d words 00=0000 01=0000 02=00fc 03=fc00 04=0070 05=7020 06=2000 07=0000
isa0 at pcib0
isadma0 at isa0
com0 at isa0 port 0x3f8/8 irq 4: ns8250, no fifo
pcppi0 at isa0 port 0x61
spkr0 at pcppi0
nvram: invalid checksum
mtrr: Pentium Pro MTRR support, 10 var ranges, 88 fixed ranges
uhub2 at uhub0 port 1 "Intel Rate Matching Hub" rev 2.00/0.00 addr 2
uvideo0 at uhub2 port 1 configuration 1 interface 0 "Apple Inc. FaceTime HD Camera (Built-in)" rev 2.00/80.25 addr 3
video0 at uvideo0
ugen0 at uhub2 port 1 configuration 1 "Apple Inc. FaceTime HD Camera (Built-in)" rev 2.00/80.25 addr 3
uhub3 at uhub1 port 1 "Intel Rate Matching Hub" rev 2.00/0.00 addr 2
run0 at uhub3 port 3 "Ralink 802.11 n WLAN" rev 2.00/1.01 addr 3
run0: MAC/BBP RT3070 (rev 0x0200), RF RT3020 (MIMO 1T1R), address 00:22:cf:0c:31:a6
uhub4 at uhub3 port 8 "Standard Microsystems product 0x2512" rev 2.00/b.b3 addr 4
uhub5 at uhub4 port 1 "Apple Inc. BRCM20702 Hub" rev 2.00/1.00 addr 5
uhidev0 at uhub5 port 1 configuration 1 interface 0 "Apple Computer product 0x820a" rev 2.00/1.00 addr 6
uhidev0: iclass 3/1, 1 report id
ukbd0 at uhidev0 reportid 1: 8 variable keys, 6 key codes
wskbd0 at ukbd0: console keyboard, using wsdisplay0
uhidev1 at uhub5 port 2 configuration 1 interface 0 "Apple Computer product 0x820b" rev 2.00/1.00 addr 7
uhidev1: iclass 3/1, 2 report ids
ums0 at uhidev1 reportid 2: 3 buttons
wsmouse0 at ums0 mux 0
ugen1 at uhub5 port 3 "Apple Inc. Bluetooth USB Host Controller" rev 2.00/1.29 addr 8
uhidev2 at uhub4 port 2 configuration 1 interface 0 "Apple Inc. Apple Internal Keyboard / Trackpad" rev 2.00/2.24 addr 9
uhidev2: iclass 3/1, 9 report ids
ukbd1 at uhidev2 reportid 1: 8 variable keys, 6 key codes, country code 33
wskbd1 at ukbd1 mux 1
wskbd1: connecting to wsdisplay0
uhid0 at uhidev2 reportid 9: input=0, output=0, feature=3
uhidev3 at uhub4 port 2 configuration 1 interface 1 "Apple Inc. Apple Internal Keyboard / Trackpad" rev 2.00/2.24 addr 9
uhidev3: iclass 3/0, 68 report ids
uhid1 at uhidev3 reportid 68: input=511, output=0, feature=0
uhidev4 at uhub4 port 2 configuration 1 interface 2 "Apple Inc. Apple Internal Keyboard / Trackpad" rev 2.00/2.24 addr 9
uhidev4: iclass 3/1, 2 report ids
ums1 at uhidev4 reportid 2: 3 buttons
wsmouse1 at ums1 mux 0
vscsi0 at root
scsibus1 at vscsi0: 256 targets
softraid0 at root
scsibus2 at softraid0: 256 targets
root on sd0a (7dbcd2eb3f9c91a4.a) swap on sd0b dump on sd0b
clock: unknown CMOS layout
sd1 at scsibus2 targ 1 lun 0: <OPENBSD, SR CRYPTO, 005> SCSI2 0/direct fixed
sd1: 147306MB, 512 bytes/sector, 301683600 sectors
```

**VMware Fusion 6.0**

```
Bitrig 0.1-current (GENERIC.MP) #1: Mon Sep 30 10:54:08 MDT 2013
    root@amd64b0.bitrig.org:/usr/src/sys/arch/amd64/compile/GENERIC.MP
    master:ac61e86719f4e1aa3c487445daa183d1f4c80b19
real mem = 4278124544 (4079MB)
avail mem = 4156182528 (3963MB)
mainbus0 at root
bios0 at mainbus0: SMBIOS rev. 2.4 @ 0xe0010 (364 entries)
bios0: vendor Phoenix Technologies LTD version "6.00" date 07/31/2013
bios0: VMware, Inc. VMware Virtual Platform
acpi0 at bios0: rev 2
acpi0: sleep states S0 S1 S4 S5
acpi0: tables DSDT FACP BOOT APIC MCFG SRAT HPET WAET
acpi0: wakeup devices PCI0(S3) USB_(S1) P2P0(S3) S1F0(S3) S2F0(S3) S3F0(S3) S4F0(S3) S5F0(S3) S6F0(S3) S7F0(S3) S8F0(S3) S9F0(S3) S10F(S3) S11F(S3) S12F(S3) S13F(S3) [...]
acpitimer0 at acpi0: 3579545 Hz, 24 bits
acpimadt0 at acpi0 addr 0xfee00000: PC-AT compat
cpu0 at mainbus0: apid 0 (boot processor)
cpu0: Intel(R) Core(TM) i7-3540M CPU @ 3.00GHz, 3470.19 MHz
cpu0: FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,APIC,SEP,MTRR,PGE,MCA,CMOV,PAT,PSE36,CFLUSH,DS,MMX,FXSR,SSE,SSE2,SS,HTT,SSE3,PCLMUL,VMX,SSSE3,CX16,PCID,SSE4.1,SSE4.2,x2APIC,POPCNT,AES,XSAVE,AVX,F16C,RDRAND,NXE,LONG,LAHF,PERF,ITSC,FSGSBASE,SMEP,ERMS
cpu0: 256KB 64b/line 8-way L2 cache
cpu0: smt 0, core 0, package 0
cpu0: apic clock running at 65MHz
cpu1 at mainbus0: apid 1 (application processor)
cpu1: Intel(R) Core(TM) i7-3540M CPU @ 3.00GHz, 3532.57 MHz
cpu1: FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,APIC,SEP,MTRR,PGE,MCA,CMOV,PAT,PSE36,CFLUSH,DS,MMX,FXSR,SSE,SSE2,SS,HTT,SSE3,PCLMUL,VMX,SSSE3,CX16,PCID,SSE4.1,SSE4.2,x2APIC,POPCNT,AES,XSAVE,AVX,F16C,RDRAND,NXE,LONG,LAHF,PERF,ITSC,FSGSBASE,SMEP,ERMS
cpu1: 256KB 64b/line 8-way L2 cache
cpu1: smt 0, core 1, package 0
cpu2 at mainbus0: apid 2 (application processor)
cpu2: Intel(R) Core(TM) i7-3540M CPU @ 3.00GHz, 3485.44 MHz
cpu2: FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,APIC,SEP,MTRR,PGE,MCA,CMOV,PAT,PSE36,CFLUSH,DS,MMX,FXSR,SSE,SSE2,SS,HTT,SSE3,PCLMUL,VMX,SSSE3,CX16,PCID,SSE4.1,SSE4.2,x2APIC,POPCNT,AES,XSAVE,AVX,F16C,RDRAND,NXE,LONG,LAHF,PERF,ITSC,FSGSBASE,SMEP,ERMS
cpu2: 256KB 64b/line 8-way L2 cache
cpu2: smt 0, core 2, package 0
cpu3 at mainbus0: apid 3 (application processor)
cpu3: Intel(R) Core(TM) i7-3540M CPU @ 3.00GHz, 3441.49 MHz
cpu3: FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,APIC,SEP,MTRR,PGE,MCA,CMOV,PAT,PSE36,CFLUSH,DS,MMX,FXSR,SSE,SSE2,SS,HTT,SSE3,PCLMUL,VMX,SSSE3,CX16,PCID,SSE4.1,SSE4.2,x2APIC,POPCNT,AES,XSAVE,AVX,F16C,RDRAND,NXE,LONG,LAHF,PERF,ITSC,FSGSBASE,SMEP,ERMS
cpu3: 256KB 64b/line 8-way L2 cache
cpu3: smt 0, core 3, package 0
ioapic0 at mainbus0: apid 4 pa 0xfec00000, version 11, 24 pins
acpimcfg0 at acpi0 addr 0xf0000000, bus 0-127
acpihpet0 at acpi0: 14318179 Hz
acpiprt0 at acpi0: bus 0 (PCI0)
acpicpu0 at acpi0
acpicpu1 at acpi0
acpicpu2 at acpi0
acpicpu3 at acpi0
acpibat0 at acpi0: BAT1 not present
acpibat1 at acpi0: BAT2 not present
acpiac0 at acpi0: AC unit online
acpibtn0 at acpi0: SLPB
acpibtn1 at acpi0: LID_
vmt0 at mainbus0
pci0 at mainbus0 bus 0
pchb0 at pci0 dev 0 function 0 "Intel 82443BX AGP" rev 0x01
ppb0 at pci0 dev 1 function 0 "Intel 82443BX AGP" rev 0x01
pci1 at ppb0 bus 1
pcib0 at pci0 dev 7 function 0 "Intel 82371AB PIIX4 ISA" rev 0x08
pciide0 at pci0 dev 7 function 1 "Intel 82371AB IDE" rev 0x01: DMA, channel 0 configured to compatibility, channel 1 configured to compatibility
pciide0: channel 0 disabled (no drives)
pciide0: channel 1 disabled (no drives)
piixpm0 at pci0 dev 7 function 3 "Intel 82371AB Power" rev 0x08: SMBus disabled
"VMware Virtual Machine Interface" rev 0x10 at pci0 dev 7 function 7 not configured
vga1 at pci0 dev 15 function 0 "VMware Virtual SVGA II" rev 0x00
wsdisplay0 at vga1 mux 1: console (80x25, vt100 emulation)
wsdisplay0: screen 1-5 added (80x25, vt100 emulation)
ppb1 at pci0 dev 17 function 0 "VMware Virtual" rev 0x02
pci2 at ppb1 bus 2
uhci0 at pci2 dev 0 function 0 "VMware Virtual UHCI" rev 0x00: apic 4 int 18
em0 at pci2 dev 1 function 0 "Intel 82545EM" rev 0x01: apic 4 int 19, address 00:0c:29:b7:fd:d3
azalia0 at pci2 dev 2 function 0 vendor "VMware", unknown product 0x1977 rev 0x09: apic 4 int 16
azalia0: codecs: VMware/0x1975
audio0 at azalia0
ehci0 at pci2 dev 3 function 0 "VMware Virtual EHCI" rev 0x00: apic 4 int 17
usb0 at ehci0: USB revision 2.0
uhub0 at usb0 "VMware EHCI root hub" rev 2.00/1.00 addr 1
ahci0 at pci2 dev 5 function 0 vendor "VMware", unknown product 0x07e0 rev 0x00: apic 4 int 19, AHCI 1.3
scsibus0 at ahci0: 32 targets
cd0 at scsibus0 targ 1 lun 0: <NECVMWar, VMware SATA CD01, 1.00> ATAPI 5/cdrom removable
usb1 at uhci0: USB revision 1.0
uhub1 at usb1 "VMware UHCI root hub" rev 1.00/1.00 addr 1
ppb2 at pci0 dev 21 function 0 "VMware Virtual PCIE-PCIE" rev 0x01
pci3 at ppb2 bus 3
mpi0 at pci3 dev 0 function 0 "Symbios Logic SAS1068" rev 0x01: apic 4 int 18
scsibus1 at mpi0: 256 targets, initiator 16
sd0 at scsibus1 targ 0 lun 0: <VMware,, VMware Virtual S, 1.0> SCSI2 0/direct fixed
sd0: 477102MB, 512 bytes/sector, 977105060 sectors
ppb3 at pci0 dev 21 function 1 "VMware Virtual PCIE-PCIE" rev 0x01
pci4 at ppb3 bus 4
ppb4 at pci0 dev 21 function 2 "VMware Virtual PCIE-PCIE" rev 0x01
pci5 at ppb4 bus 5
ppb5 at pci0 dev 21 function 3 "VMware Virtual PCIE-PCIE" rev 0x01
pci6 at ppb5 bus 6
ppb6 at pci0 dev 21 function 4 "VMware Virtual PCIE-PCIE" rev 0x01
pci7 at ppb6 bus 7
ppb7 at pci0 dev 21 function 5 "VMware Virtual PCIE-PCIE" rev 0x01
pci8 at ppb7 bus 8
ppb8 at pci0 dev 21 function 6 "VMware Virtual PCIE-PCIE" rev 0x01
pci9 at ppb8 bus 9
ppb9 at pci0 dev 21 function 7 "VMware Virtual PCIE-PCIE" rev 0x01
pci10 at ppb9 bus 10
ppb10 at pci0 dev 22 function 0 "VMware Virtual PCIE-PCIE" rev 0x01
pci11 at ppb10 bus 11
ppb11 at pci0 dev 22 function 1 "VMware Virtual PCIE-PCIE" rev 0x01
pci12 at ppb11 bus 12
ppb12 at pci0 dev 22 function 2 "VMware Virtual PCIE-PCIE" rev 0x01
pci13 at ppb12 bus 13
ppb13 at pci0 dev 22 function 3 "VMware Virtual PCIE-PCIE" rev 0x01
pci14 at ppb13 bus 14
ppb14 at pci0 dev 22 function 4 "VMware Virtual PCIE-PCIE" rev 0x01
pci15 at ppb14 bus 15
ppb15 at pci0 dev 22 function 5 "VMware Virtual PCIE-PCIE" rev 0x01
pci16 at ppb15 bus 16
ppb16 at pci0 dev 22 function 6 "VMware Virtual PCIE-PCIE" rev 0x01
pci17 at ppb16 bus 17
ppb17 at pci0 dev 22 function 7 "VMware Virtual PCIE-PCIE" rev 0x01
pci18 at ppb17 bus 18
ppb18 at pci0 dev 23 function 0 "VMware Virtual PCIE-PCIE" rev 0x01
pci19 at ppb18 bus 19
ppb19 at pci0 dev 23 function 1 "VMware Virtual PCIE-PCIE" rev 0x01
pci20 at ppb19 bus 20
ppb20 at pci0 dev 23 function 2 "VMware Virtual PCIE-PCIE" rev 0x01
pci21 at ppb20 bus 21
ppb21 at pci0 dev 23 function 3 "VMware Virtual PCIE-PCIE" rev 0x01
pci22 at ppb21 bus 22
ppb22 at pci0 dev 23 function 4 "VMware Virtual PCIE-PCIE" rev 0x01
pci23 at ppb22 bus 23
ppb23 at pci0 dev 23 function 5 "VMware Virtual PCIE-PCIE" rev 0x01
pci24 at ppb23 bus 24
ppb24 at pci0 dev 23 function 6 "VMware Virtual PCIE-PCIE" rev 0x01
pci25 at ppb24 bus 25
ppb25 at pci0 dev 23 function 7 "VMware Virtual PCIE-PCIE" rev 0x01
pci26 at ppb25 bus 26
ppb26 at pci0 dev 24 function 0 "VMware Virtual PCIE-PCIE" rev 0x01
pci27 at ppb26 bus 27
ppb27 at pci0 dev 24 function 1 "VMware Virtual PCIE-PCIE" rev 0x01
pci28 at ppb27 bus 28
ppb28 at pci0 dev 24 function 2 "VMware Virtual PCIE-PCIE" rev 0x01
pci29 at ppb28 bus 29
ppb29 at pci0 dev 24 function 3 "VMware Virtual PCIE-PCIE" rev 0x01
pci30 at ppb29 bus 30
ppb30 at pci0 dev 24 function 4 "VMware Virtual PCIE-PCIE" rev 0x01
pci31 at ppb30 bus 31
ppb31 at pci0 dev 24 function 5 "VMware Virtual PCIE-PCIE" rev 0x01
pci32 at ppb31 bus 32
ppb32 at pci0 dev 24 function 6 "VMware Virtual PCIE-PCIE" rev 0x01
pci33 at ppb32 bus 33
ppb33 at pci0 dev 24 function 7 "VMware Virtual PCIE-PCIE" rev 0x01
pci34 at ppb33 bus 34
isa0 at pcib0
isadma0 at isa0
com0 at isa0 port 0x3f8/8 irq 4: ns16550a, 16 byte fifo
com1 at isa0 port 0x2f8/8 irq 3: ns16550a, 16 byte fifo
pckbc0 at isa0 port 0x60/5
pckbd0 at pckbc0 (kbd slot)
pckbc0: using irq 1 for kbd slot
wskbd0 at pckbd0: console keyboard, using wsdisplay0
pms0 at pckbc0 (aux slot)
pckbc0: using irq 12 for aux slot
wsmouse0 at pms0 mux 0
pcppi0 at isa0 port 0x61
spkr0 at pcppi0
lpt0 at isa0 port 0x378/4 irq 7
mtrr: Pentium Pro MTRR support, 8 var ranges, 88 fixed ranges
uhidev0 at uhub1 port 1 configuration 1 interface 0 "VMware VMware Virtual USB Mouse" rev 1.10/1.02 addr 2
uhidev0: iclass 3/0
ums0 at uhidev0: 16 buttons, Z dir
wsmouse1 at ums0 mux 0
uhidev1 at uhub1 port 1 configuration 1 interface 1 "VMware VMware Virtual USB Mouse" rev 1.10/1.02 addr 2
uhidev1: iclass 3/0
ums1 at uhidev1: 16 buttons, Z dir
wsmouse2 at ums1 mux 0
uhub2 at uhub1 port 2 "vendor 0x0e0f VMware Virtual USB Hub" rev 1.10/1.00 addr 3
ugen0 at uhub2 port 1 "VMware Virtual Bluetooth Adapter" rev 2.00/1.00 addr 4
vscsi0 at root
scsibus2 at vscsi0: 256 targets
softraid0 at root
scsibus3 at softraid0: 256 targets
root on sd0a (7dbcd2eb3f9c91a4.a) swap on sd0b dump on sd0b
sd1 at scsibus3 targ 1 lun 0: <OPENBSD, SR CRYPTO, 005> SCSI2 0/direct fixed
sd1: 147306MB, 512 bytes/sector, 301683600 sectors
```


 Enjoy!
/marco