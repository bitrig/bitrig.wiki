# Upgrading your system locally

The following steps much be accomplished in sequential order

## 1) Compiling and installing the kernel

> cd /sys/arch/$(uname -m)/conf
>
> config GENERIC
>
> cd ../compile/GENERIC
>
> make clean
>
> make -j$(sysctl hw.ncpu|cut -d= -f2)
>
> make install

At this point you want to reboot once by issuing  :

> shutdown -r now 

## 2) Compiling and installing the rest of the system

The following commands will update the system excluding /etc /bsd , and will create the installation sets

> cd /usr/src
> 
> make snap 

# The following command will just upgrade your system locally without creating the installation sets:

> make buildworld

# To upgrade and merge your /etc with any new changes after that run :

> sysmerge
