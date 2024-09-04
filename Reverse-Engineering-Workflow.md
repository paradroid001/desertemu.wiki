# Reverse Engineering: Part 1 - Firmware Reconnaissance and Information Gathering


## Install Packages
```
sudo apt install -y \
  binwalk \
  john \
  qemu-user-static \
  qemu-system-<arch> \
  unzip
```

## Download the firmware
``` bash
$ wget "https://static.tp-link.com/upload/firmware/2023/202308/20230807/Archer%20C20(US)_V6_230307.zip"
```

## Unzip it
``` bash
$ unzip Archer\ C20\(US\)_V6_230307.zip
Archive:  Archer C20(US)_V6_230307.zip
  inflating: Archer_C20v6_US_0.9.1_4.19_up_boot[230307-rel40660].bin
  inflating: How to upgrade TP-LINK Wireless AC Router(New VI).pdf
```

## Analyse its structure
``` bash
$ binwalk Archer_C20v6_US_0.9.1_4.19_up_boot\[230307-rel40660\].bin

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
81088         0x13CC0         U-Boot version string, "U-Boot 1.1.3 (Mar  7 2023 - 11:05:17)"
132096        0x20400         LZMA compressed data, properties: 0x5D, dictionary size: 8388608 bytes, uncompressed size: 3441784 bytes
1442304       0x160200        Squashfs filesystem, little endian, version 4.0, compression:xz, size: 6457836 bytes, 736 inodes, blocksize: 131072 bytes, created: 2023-03-07 03:19:00
```

## Extract the file system
``` bash
$ binwalk -e Archer_C20v6_US_0.9.1_4.19_up_boot\[230307-rel40660\].bin

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
81088         0x13CC0         U-Boot version string, "U-Boot 1.1.3 (Mar  7 2023 - 11:05:17)"
132096        0x20400         LZMA compressed data, properties: 0x5D, dictionary size: 8388608 bytes, uncompressed size: 3441784 bytes
1442304       0x160200        Squashfs filesystem, little endian, version 4.0, compression:xz, size: 6457836 bytes, 736 inodes, blocksize: 131072 bytes, created: 2023-03-07 03:19:00
```

``` bash
$ ls
'Archer C20(US)_V6_230307.zip'
'Archer_C20v6_US_0.9.1_4.19_up_boot[230307-rel40660].bin'
'How to upgrade TP-LINK Wireless AC Router(New VI).pdf'
'_Archer_C20v6_US_0.9.1_4.19_up_boot[230307-rel40660].bin.extracted'
```

``` bash
$ ls _Archer_C20v6_US_0.9.1_4.19_up_boot\[230307-rel40660\].bin.extracted/
160200.squashfs  20400  20400.7z  squashfs-root  squashfs-root-0
```

``` bash
$ cd _Archer_C20v6_US_0.9.1_4.19_up_boot\[230307-rel40660\].bin.extracted/squashfs-root
$ ls
bin  dev  etc  lib  linuxrc  mnt  proc  sbin  sys  usr  var  web
```

### Alternatively, extract the file system with 7zip
Sometimes, you may need to extract the firmware with another tool, for example if the firmware is a `.img` file. In this case, use 7zip like so:
``` bash
$ 7z x <file>
```

## Find the CPU architecture the binary is intended to run on
``` bash
$ ls bin/
ash      cat    cp    df     echo  kill   ls     mount    pidof  ping6  rm   sh     umount
busybox  chmod  date  dmesg  grep  login  mkdir  netstat  ping   ps     sed  sleep
$ file bin/busybox
bin/busybox: ELF 32-bit LSB executable, MIPS, MIPS32 rel2 version 1 (SYSV), dynamically linked, interpreter /lib/ld-uClibc.so.0, stripped
```

Here we can see that the architecture is little-endian 32-bit MIPS.

## Locate files of interest
### Passwords
``` bash
$ find . -iname *pass*
./web/main/password.htm
./web/img/login/password.png
./etc/passwd.bak
./etc/web/CA/img/login/password.gif
./etc/passwd
./lib/modules/ipv6_pass_through.ko
```

### Certificates and Keys
``` bash
$ find . -iname *.pem
$ find . -iname *rsa*
$ find . -iname *.cer
./etc/cloud/2048_newroot.cer
```

## Crack passwords with John the Ripper
``` bash
$ john etc/passwd.bak
Loaded 1 password hash (md5crypt [MD5 32/64 X2])
Will run 16 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
1234             (admin)
1g 0:00:00:01 100% 2/3 0.9900g/s 9096p/s 9096c/s 9096C/s 123456..Peter
Use the "--show" option to display all of the cracked passwords reliably
Session completed
```

``` bash
$ john --show etc/passwd.bak
admin:1234:0:0:root:/:/bin/sh

1 password hash cracked, 0 left
```

Here we can see a password of 1234 for the admin user in an old `passwd` file.



--------------------------------------------------------------------------
# Reverse Engineering: Part 2 - Running the Firmware on an Emulated System

## Find the Linux kernel version
``` bash
$ ls lib/modules/
afc.ko  ipt_STAT.ko  ipv6_pass_through.ko  kmdir  l2tp_ppp.ko  pppol2tp.ko  pptp.ko  tp_domain.ko
```

``` bash
$ modinfo lib/modules/tp_domain.ko
filename:       /home/crisp/desertemu/test/firmware/TPLINK-Archer-C20/extractedfs/lib/modules/tp_domain.ko
alias:          tp_domain
description:    The domain name tplinklogin.net.
author:         Huang Wenzhong <huangwenzhong@tp-link.net>
license:        GPL
depends:
vermagic:       2.6.36 mod_unload MIPS32_R2 32BIT
parm:           lan_ip:uint
parm:           lan_domain_buffer:charp
parm:           anydns:int
```

Here we can see the kernel module is version 2.6.36, compiled for MIPS 32-bit architecture.

## Find the required libraries
``` bash
$ readelf -d bin/busybox

Dynamic section at offset 0x148 contains 21 entries:
  Tag        Type                         Name/Value
 0x00000001 (NEEDED)                     Shared library: [libcrypt.so.0]
 0x00000001 (NEEDED)                     Shared library: [libm.so.0]
 0x00000001 (NEEDED)                     Shared library: [libc.so.0]
 0x0000000c (INIT)                       0x402a28
 0x0000000d (FINI)                       0x446060
 0x00000004 (HASH)                       0x400218
 0x00000005 (STRTAB)                     0x401f78
 0x00000006 (SYMTAB)                     0x400b48
 0x0000000a (STRSZ)                      2733 (bytes)
 0x0000000b (SYMENT)                     16 (bytes)
 0x70000016 (MIPS_RLD_MAP)               0x45c854
 0x00000015 (DEBUG)                      0x0
 0x00000003 (PLTGOT)                     0x45c860
 0x70000001 (MIPS_RLD_VERSION)           1
 0x70000005 (MIPS_FLAGS)                 NOTPOT
 0x70000006 (MIPS_BASE_ADDRESS)          0x400000
 0x7000000a (MIPS_LOCAL_GOTNO)           44
 0x70000011 (MIPS_SYMTABNO)              323
 0x70000012 (MIPS_UNREFEXTNO)            34
 0x70000013 (MIPS_GOTSYM)                0x2e
 0x00000000 (NULL)                       0x0
```

## Get the Linux kernel
As shown above, I need Linux kernel 2.6.36 compiled for little-endian 32-bit MIPS.

### Where possible, download a pre-built kernel
Here are some good resources:
* https://people.debian.org/~aurel32/qemu/
* https://people.debian.org/~gio/dqib/

Unfortunately in the case of the TPLINK router, there isn't a 2.6.36 kernel readily available for MIPS.

### With Buildroot
#### Download and extract Buildroot
``` bash
$ wget https://buildroot.org/downloads/buildroot-2013.02-rc1.tar.gz
$ tar -xvf buildroot-2013.02-rc1.tar.gz
$ cd buildroot-2013.02-rc1
```

#### Install build pre-requisites
**NOTE:** This list is mostly taken from the mandatory packages in the [buildroot manual](https://buildroot.org/downloads/manual/manual.html). 
``` bash
$ sudo apt install -y \
	sed \
	make \
	binutils \
	build-essential \
	diffutils \
	gcc \
	g++ \
	bash \
	patch \
	gzip \
	bzip2 \
	perl \
	tar \
	cpio \
	unzip \
	rsync \
	file \
	bc \
	findutils \
	wget \
	ncurses-dev \
        bison \
        flex \
        makeinfo \
```

#### Install texinfo from source
This is required when using Ubuntu 14.04, because the version in the apt repo (5.2.0) is not backwards compatible and causes errors during the build process.
```
$ wget http://ftp.gnu.org/gnu/texinfo/texinfo-4.13.tar.gz
$ tar -xvf texinfo-4.13.tar.gz
$ cd texinfo-4.13
$ ./configure
$ make
$ sudo make install
```

#### Display pre-defined build configs
In newer versions of buildroot, you can run:
```
$ make list-defconfigs | grep mips
  qemu_mips32r2_malta_defconfig       - Build for qemu_mips32r2_malta
  qemu_mips32r2el_malta_defconfig     - Build for qemu_mips32r2el_malta
  qemu_mips32r6_malta_defconfig       - Build for qemu_mips32r6_malta
  qemu_mips32r6el_malta_defconfig     - Build for qemu_mips32r6el_malta
  qemu_mips64_malta_defconfig         - Build for qemu_mips64_malta
  qemu_mips64el_malta_defconfig       - Build for qemu_mips64el_malta
  qemu_mips64r6_malta_defconfig       - Build for qemu_mips64r6_malta
  qemu_mips64r6el_malta_defconfig     - Build for qemu_mips64r6el_malta
```

In older versions, you should just list the `configs/` directory:
```
$ ls configs/
armadeus_apf9328_defconfig  calao_snowball_defconfig       pandaboard_defconfig             qemu_ppc_mpc8544ds_defconfig
arm_foundationv8_defconfig  calao_usb_a9260_defconfig      phy3250_defconfig                qemu_ppc_virtex_ml507_defconfig
at91rm9200df_defconfig      calao_usb_a9263_defconfig      qemu_arm_nuri_defconfig          qemu_sh4_r2d_defconfig
at91sam9260dfc_defconfig    calao_usb_a9g20_lpw_defconfig  qemu_arm_versatile_defconfig     qemu_sparc_ss10_defconfig
at91sam9261ek_defconfig     ea3250_defconfig               qemu_arm_vexpress_defconfig      qemu_x86_64_defconfig
at91sam9263ek_defconfig     fdi3250_defconfig              qemu_microblazebe_mmu_defconfig  qemu_x86_defconfig
at91sam9g20dfc_defconfig    integrator926_defconfig        qemu_microblazeel_mmu_defconfig  s6lx9_microboard_defconfig
atngw100_defconfig          kb9202_defconfig               qemu_mips64_malta_defconfig      sheevaplug_defconfig
atstk100x_defconfig         mini2440_defconfig             qemu_mipsel_malta_defconfig
beaglebone_defconfig        mx53loco_defconfig             qemu_mips_malta_defconfig
calao_qil_a9260_defconfig   nitrogen6x_defconfig           qemu_ppc_g3beige_defconfig
```

#### Make a build config for the MIPS32 LSB architecture
```
$ make qemu_mips32r2el_malta_defconfig
#
# configuration written to /mnt/c/develop/buildroot-2024.05.2/.config
#
```

#### Configure the make settings
```
$ make menuconfig
> Target Architecture --->
MIPS (little endian)
> Target Architecture Variant --->
mips 32r2
> Toolchain --->
> Kernel Headers --->
Manually specified Linux version
> (...) linux version
2.6.36
> uClibc C library Version --->
0.9.33.x
> Binutils Version --->
binutils 2.20.1
> GCC compiler Version --->
gcc 4.3.x
> Enable compiler tls support
y
> Filesystem images --->
> ext2 root filesystem
y
> tar the root filesystem
n
> Kernel --->
> Kernel version --->
Same as toolchain kernel headers
> Defconfig name
malta
> Exit
> Yes to save
```

`make uclibc-menuconfig`
#### Build the kernel
```
$ make -j1 V=1 2>&1 | tee build.log
$ sudo make modules_install
$ sudo make install
```

**NOTE:** If you get a path error (i.e. `Your PATH contains spaces, TABs, and/or newline (\n) characters. This doesn't work. Fix you PATH.`) while running make, this is because you are using WSL and have spaces in your PATH - yay! Here's how to remove them:
1. Append the below to your `/etc/wsl.conf`, creating the file if necessary.
```
[interop]
appendWindowsPath=false
```
2. Shutdown WSL (in a Windows Command Prompt).
```
wsl --shutdown
```
3. Bring up a new WSL terminal.
4. Confirm WIndows paths have been removed
```
$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/usr/lib/wsl/lib:/snap/bin
```

### Manually with make

#### Install pre-requisites
``` bash
$ sudo apt install -y \
	build-essential \
	make \
	ncurses-dev
```

#### Download and extract a kernel
A complete archive of Linux kernels can be found [here](https://mirrors.edge.kernel.org/pub/linux/kernel/). I will download and extract the tarball for 2.6.36.
``` bash
$ wget https://mirrors.edge.kernel.org/pub/linux/kernel/v2.6/linux-2.6.36.tar.gz
$ tar xzf linux-2.6.36.tar.gz
$ ls
linux-2.6.36         linux-2.6.36.tar.gz
$ cd linux-2.6.36
$ ls
COPYING        Kbuild       README          block    firmware  init    lib  samples   sound  virt
CREDITS        MAINTAINERS  REPORTING-BUGS  crypto   fs        ipc     mm   scripts   tools
Documentation  Makefile     arch            drivers  include   kernel  net  security  usr
```

```
$ make menuconfig
```
This will launch an interface to customise the kernel configuration. I will leave the default options and select Exit, making sure to save the config.

```
$ make
```

If you receive the error `cc1: error: code model kernel does not support PIC mode`, append `-fno-pie` to `KBUILD_CFLAGS += $(KCFLAGS)` in the Makefile like so:
```
ifneq ($(KCFLAGS),)
        $(call warn-assign,CFLAGS)
        KBUILD_CFLAGS += $(KCFLAGS) -fno-pie
```

### Download the rootfs
Modern Debian uses ext4 as its file system, however Linux kernel 2.6.36 only supports up to ext3, so I will use an old version of Debian (squeeze) that uses ext3.
``` bash
$ wget https://people.debian.org/~aurel32/qemu/mipsel/debian_squeeze_mipsel_standard.qcow2
```

## Create an emulated system to run the binary on
``` bash
qemu-system-mipsel -M       malta \
			       -kernel  vmlinux-2.6.32-5-4kc-malta \
				   -hda     debian_squeeze_mipsel_standard.qcow2 \
				   -append "root=/dev/sda1 console=tty0" \
				   -device e1000-82545em,netdev=user.0 \
				   -netdev user,id=user.0,hostfwd=tcp::5555-:22
```

When prompted, login with the below credentials:
```
Login: root
Password: root
```

#### ==An alternative that isn't currently working :)==
``` bash
qemu-system-mipsel -M      malta \
				   -m      256 \
				   -kernel <kernel_image> \
				   -nographic \
                   -hda    <disk_image> \
				   -net nic,model=e1000 \
				   -net user, \
                        hostfwd=tcp::2222=:22, \
                        hostfwd=tcp::9000-:9000 \
				   -no-reboot \
				   -append "root=/dev/hda console=uart0"
```

## Send the filesystem to the QEMU VM 
### Create a tarball of the squashfs-root directory
``` bash
$ tar czf fs.tar.gz squashfs-root/
```

### Send it to the VM using SCP
Ideally, this should work in most cases:
``` bash
$ scp -P5555 fs.tar.gz root@127.0.0.1:/root
```

However, if you get the error `Unable to negotiate with 127.0.0.1 port 5555: no matching host key type found. Their offer: ssh-rsa,ssh-dss`, then you will have to specify an acceptable public key authentication algorithm like so:
``` bash
$ scp -o HostKeyAlgorithms=ssh-rsa -P5555 fs.tar.gz root@127.0.0.1:/root
```

Another issue can arise if you shutdown the VM and start a new instance, thereby creating a new public key on the VM, triggering a "remote host identification has changed" warning/ error. To get around this, don't check for known hosts like so:
``` bash
$ scp -o HostKeyAlgorithms=ssh-rsa -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -q -P5555 fs.tar.gz root@127.0.0.1:/root
```
## Extract the filesystem on QEMU
``` shell
root@debian-mipsel:~# tar xzf fs.tar.gz
```

## Run shell with the squashfs as the root dir
``` shell
root@debian-mipsel:~# cd squashfs-root
root@debian-mipsel:~/squashfs-root# chroot . ./bin/sh
```

## Run the install script
``` shell
/ # ./etc/init.d/rcS
```
