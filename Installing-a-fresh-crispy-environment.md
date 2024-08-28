## Base software
1. windows update - you might need to do this several times, but you want to update to at least windows v 19044 (use winver)
2. wsl --install
3. Install windows terminal from https://github.com/microsoft/terminal
4. Open windows terminal, open ubuntu terminal for the first time.
	- username to create is crisp, pwd is crisp.
5. Install Brave - just so you don't have to use Edge
6. Download and install vscode: https://code.visualstudio.com/docs/?dv=win64user
7. Download and install docker desktop: https://www.docker.com/products/docker-desktop/
8. Install docker for WSL: https://docs.docker.com/engine/install/ubuntu/ (the commands are...)
   Add Docker's official GPG key:
```
   sudo apt-get update
   sudo apt-get install ca-certificates curl
   sudo install -m 0755 -d /etc/apt/keyrings
   sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
   sudo chmod a+r /etc/apt/keyrings/docker.asc
```

   Add the repository to Apt sources:
   ```
   echo \
    "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
    $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
   sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   sudo apt-get update
   ```
   And then...
   ```
   sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   ```
   9. Create c:/develop, and then clone desert emu into there from wsl via https:

### GOTCHAS:
Dell XPS 15 9510  - Trackpad not working properly?:
In Device Manager, uncheck the 'Allow this PC to save power by turning off this device' in the Power Management tab for the following devices:
System Devices:
	Intel(R) Serial IO I2C Host Controller - 43E8
	Intel(R) Serial IO I2C Host Controller - 43E9
Human Interface Devices:
	I2C HID Device (all)

TPLINK Buildroot:
- make defconfig-[qemu-mips32r2el] <--something like this...
- then make menuconfig to customise it
- after setting custom kernel to 2.6.36
- and also setting headers to be the same (in ToolChain)

you build and then uclibc build fails because of some error with the clock_adjtime syscall missing.
Surmised: newer uclibc expects this from a 6.6x kernel, but old kernel version (2.6.36) wouldn't have it.
- so we need to go back to an older uclibc. Inspecting the firmware extract we see that the /lib/uclibc so is marked 0.9.33.2

We can build with a custom UCLIBC with:
make UCLIBC_VERSION=0.9.33.2
BUT it will try to download that version from the buildroot 'repository'.
- this will fail because their uclibc versions only go back to 1.0.29
SO:
Had to download custom uclibc, (from uclibc.org)
put it in dl/uclibc, 
rename it to have -ng in the title like seems to be expected (dl/uclibc/uClibc-ng-0.9.33.2/tar.xz)
then update the uclibc.hash file in packages/uclibc to have the sha256 and filename, which I got from the .sign file on uclibc.org/downloads
- i.e. the line:sha256  62333167b79afb0b25a843513288c67b59547acf653e8fbe62ee64e71ebd1587  uClibc-ng-0.9.33.2.tar.xz
- also had to move those two patch files out of the way (I looked inside, they were both from 2001, well after 0.9.33.x) otherwise it will try to patch the older source for uclibc which ovbviously won't work.
THEN:
make UCLIBC_VERSION=0.9.33.2

Next issue: seedrng can't compile because of CLOCK_BOOTTIME.
Error is:
miscutils/seedrng.c: In function 'seedrng_main':
miscutils/seedrng.c:231:23: error: 'CLOCK_BOOTTIME' undeclared (first use in this function); did you mean 'CLOCK_REALTIME'?
  231 |         clock_gettime(CLOCK_BOOTTIME, &timestamp[1]);
      |                       ^~~~~~~~~~~~~~
      |                       CLOCK_REALTIME

Might need a patch similar to:https://lore.kernel.org/buildroot/20150222114547.D6728807C2@busybox.osuosl.org/
