# Changelog

- **1.0 (2025-12-01)**  
  - Initial public release inspired by Cheat Engine’s DBK driver on Windows  
  - Kernel module `snakedrv.ko` with privileged memory access and hardware breakpoints  
  - Userland library `libsnakedrv` (C++ API)  
  - DKMS support for kernel updates  
  - Security artifacts: udev, AppArmor, SELinux  
  - Automation script `deploy.sh`
