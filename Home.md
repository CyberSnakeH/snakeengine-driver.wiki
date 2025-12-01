# SnakeEngine Driver Wiki

Welcome to the technical wiki for the SnakeEngine Linux driver and its userland library. This wiki is the authoritative companion to the codebase and documents how to build, install, operate, and extend the driver.

> Inspired by Cheat Engine’s DBK driver on Windows, SnakeEngine delivers privileged memory access, region discovery, and hardware breakpoints for Linux targets.

## Contents
- [Architecture](Architecture.md)
- [Installation](Installation.md)
- [API Usage (C++)](API.md)
- [Security Hardening](Security.md)
- [Troubleshooting](Troubleshooting.md)
- [FAQ](FAQ.md)
- [Contributing](Contributing.md)
- [Changelog](Changelog.md)

## Quick Start
1) Install prerequisites and build/install everything:
```
./deploy.sh build
sudo ./deploy.sh install
sudo ./deploy.sh load
```
2) Link your app against `libsnakedrv` and include `libsnakedrv.hpp`.
3) Attach to a PID, read/write memory, and set hardware breakpoints (see [API Usage](API.md)).

## Support Scope
This wiki covers the Linux driver (`snakedrv.ko`), the C++ userland library (`libsnakedrv`), DKMS integration, and optional security policies (udev, AppArmor, SELinux). UI and higher-level tooling (e.g., SnakeEngine GUI) are out of scope.***
