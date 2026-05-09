# RK322x-Multitool
RK322x Multitool — Minimal Rebuild (Angel Industries Edition)
This repository contains a from‑scratch rebuild of the RK322x Multitool image, constructed manually on Linux using BusyBox, a minimal rootfs, and injected Rockchip bootloader stages.

This project exists for two reasons:

To document a clean, reproducible build path for a minimal RK322x rescue/flash tool

To serve as the first public artifact of Angel Industries, demonstrating the builder‑author ethos: precise, minimal, artifact‑driven engineering

✦ Features
Minimal BusyBox‑based root filesystem

FAT32 boot partition

Rockchip idbloader.img + u-boot.itb injected at correct offsets

Clean, reproducible build steps

Fully bootable on RK322x TV boxes

No external build systems, no Yocto, no Buildroot — pure manual craftsmanship

✦ Build Summary
The image is built by:

Creating a loop‑back image

Partitioning it

Formatting the FAT partition

Copying a minimal rootfs

Installing BusyBox

Creating required device nodes

Injecting Rockchip bootloader stages

Compressing the final artifact

The final output is:

Code
multitool.img.xz
ready to flash to an SD card.

✦ Flashing
On Linux:

bash
xzcat multitool.img.xz | sudo dd of=/dev/sdX bs=4M status=progress
sync
Replace /dev/sdX with your SD card.

✦ Booting
Insert the SD card into your RK322x box and power it on.
The Multitool environment will load into RAM and provide:

NAND/eMMC backup

NAND/eMMC erase

Image flashing

UART‑friendly BusyBox shell

✦ Credits
This rebuild is based on the original Multitool concept from the Armbian community, re‑implemented manually by Angel Industries as a clean, minimal, reproducible artifact.
