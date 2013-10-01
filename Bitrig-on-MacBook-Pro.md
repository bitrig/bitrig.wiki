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
* Native retina resolution in X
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

 Enjoy!
/marco