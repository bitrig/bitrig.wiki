## Upgrading system locally from source.

These instruction will help you follow the bleeding edge Bitrig `master` code on your machine. The following steps have to be performed in sequential order described below. Please read carefully the instructions before starting.

## Add user to wsrc

Add your user to wsrc group

## Preparing when starting from 1.0

If you are upgrade from bitrig-1.0 then you must do the following prior to starting the upgrade process

> rm -r /var/tmp 

> ln -sf /tmp /var/tmp

## 1) Update your local sources

### System sources

> cd /usr/src
>
> git clone https://github.com/bitrig/bitrig.git . 

The `git clone` command is to be used only the first time you need the sources subsequently to keep up to date you will only need to issue the following commands:

> cd /usr/src
> 
> git pull


### Xenocara sources

> cd /usr/xenocara
> 
> git clone https://github.com/bitrig/bitrig-xenocara.git .

The `git clone` command is to be used only the first time you need the sources subsequently to keep up to date you will only need to issue the following commands:

> cd /usr/xenocara 
> 
> git pull

## 2) Compiling and installing the Kernel

> cd /sys/arch/$(uname -m)/conf
>
> config GENERIC
>
> cd ../compile/GENERIC
>
> make clean
>
> make -j$(sysctl -n hw.ncpu)
>
> make install

At this point you want to reboot once by issuing `shutdown -r now` command before continuing with the rest of these instructions.

## 3) Compiling and installing the World

The following commands will update the system world excluding `/etc` `/bsd` and will create the installation sets. If `/usr/snap` does not exist then create it using the following command `mkdir -p /usr/snap` then :

>
> cd /usr/src
>
> make snap 
>
> make -j $(sysctl -n hw.ncpu) snap

## 4) Compiling and installing Xenocara

If you are running Xorg then you will need to also upgrade Xenocara.

> cd /usr/xenocara
>
> make -j $(sysctl -n hw.ncpu) snap

## Alternative way

Alternatively if you do not want to create the installation sets in the above instructions steps `3)` and `4)`, instead of `make snap` use `make buildworld`. Please note that `make buildworld` does not need a `/usr/snap` directory since no installations sets will be created.

## 5) Merging and upgrading /etc content

To upgrade and merge your /etc with any new changes issue the `sysmerge` command and follow the instructions.

## Finding the sets

If you have used the `make snap` type command above, installations sets have been generated in /usr/snap/ARCH as such to go in that location use following command:

> cd /usr/snap/$(uname -m)

The sets are in the directory `release` for the system and `xrelease` for xenocara.