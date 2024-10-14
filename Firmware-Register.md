# Firmware Register

| Manufacturer | Device       | Firmware Version      | Architecture   | Linux Kernel | Required Libraries                          | C Standard Library | Compiler Version                     |
| ------------ | ------------ | --------------------- | -------------- | ------------ | ------------------------------------------- | ------------------ | ------------------------------------ |
| NETGEAR      | Netgear N150 | WNR1000v2-V1.1.2.60NA | MIPS I 32 MSB  | 2.6.15       | libcrypt.so.0<br>libgcc_s.so.1<br>libc.so.0 | uClibc-0.9.28      | gcc 3.0 to 3.4.2                     |
| TP-Link      | Archer C20   | v6_US_0.9.1_4.19      | MIPS r2 32 LSB | 2.6.36       | libcrypt.so.0<br>libm.so.0<br>libc.so.0     | uClibc-0.9.33.2    | gcc 3.3.2<br>(with Buildroot: 4.6.3) |
|              | Archer MR400 | V4.30_220518          | MIPS r2 32 LSB | 2.6.36       | libcrypt.so.0<br>libc.so.0 | uClibc-0.9.33.2 | gcc 3.3.2<br>(with Buildroot: 4.6.3) |
> Note:
> * Architecture discovered using `file bin/*`
> * Linux kernel discovered using `modinfo lib/modules/*.ko`
> * Libraries discovered using `readelf -d bin/*`
> * C library discovered simply using a combination of:
> 	* `ls lib/` and looking for shared objects named `glibc`, `uclibc`, or `musl` and their version numbers
> 	* `file lib/libc.so*`
> * GCC version discovered using `strings lib/* | grep -i gcc`