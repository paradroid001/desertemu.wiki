# Reverse Engineering: Part 1 - Firmware Reconnaissance and Information Gathering: A Walkthrough


## Install Packages
```
sudo apt install -y \
	binwalk \
	john \
	qemu-user-static \
	qemu-system-<arch> \
	unzip \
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