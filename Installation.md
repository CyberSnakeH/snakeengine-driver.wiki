# Installation

This page covers building, installing, and maintaining the driver and library. Use `deploy.sh` for a fully automated path.

## Prerequisites
- Linux headers matching the running kernel
- Build tools: gcc/g++, make, clang/llvm, cmake
- libelf development headers
- DKMS (recommended) for kernel updates
- Optional: AppArmor (`apparmor_parser`), SELinux tooling (`selinux-policy-devel`/`checkpolicy`)

## One-Liner (Recommended)
```bash
./deploy.sh build
sudo ./deploy.sh install
sudo ./deploy.sh load
```

## `deploy.sh` Commands
- `deps` (root): install build dependencies
- `build`: build kernel module + userland lib
- `install` (root): install everything (DKMS by default), udev, modprobe config, security profiles if available
- `uninstall` (root): remove module, DKMS, libs, configs, security artifacts
- `load` / `unload` / `reload` (root): control the module
- `status`: show module/DKMS/device state and recent dmesg lines
- `clean`: remove build artifacts
- `vm`: optional rsync to a VM
- Options: `--debug`, `--no-dkms`, `--no-selinux`, `--no-apparmor`, `--force`, `--prefix=PATH`, `-j/--jobs N`

## Manual Build (kernel)
```bash
cd kernel
make
sudo insmod snakedrv.ko   # or sudo modprobe snakedrv
```

## Manual Build (userland)
```bash
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
# or manual: clang++ -std=c++20 -fPIC -I../userland/include -shared ../userland/src/libsnakedrv.cpp -o libsnakedrv.so
```

## Installation Paths (default prefix `/usr/local`)
- Libraries: `/usr/local/lib/libsnakedrv.so` (and `.a` if built)
- Headers: `/usr/local/include/snakeengine/`
- Device: `/dev/snakedrv`
- Modprobe config: `/etc/modprobe.d/snakedrv.conf`
- udev: `/etc/udev/rules.d/99-snakedrv.rules`
- DKMS source: `/usr/src/snakedrv-<version>/` (if DKMS enabled)

## Post-Install
```bash
sudo modprobe snakedrv
sudo usermod -aG snakeengine $USER   # access to /dev/snakedrv
udevadm control --reload-rules && udevadm trigger
```

## Removal
```bash
sudo ./deploy.sh uninstall
sudo ./deploy.sh unload   # if still loaded
```

## Notes
- Secure Boot may require module signing.
- Keep `debug_level` to 1 in production; increase only for debugging.
