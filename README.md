
# Embedded Linux Architecture Analysis on ARM9 Industrial Device

## Overview
This project documents the architectural and system-level analysis of a legacy ARM9-based embedded Linux device (BEL Census Tablet).

The objective was to explore:
- Bootloader chain
- NAND flash (MTD partitions)
- UBIFS filesystem
- USB subsystem
- Android security model
- SD card compatibility limitations

---

## Hardware Specifications

- CPU: ARM926EJ-S
- SoC: TI OMAP-L138
- RAM: ~256MB
- Kernel: Linux 2.6.32
- Filesystem: UBIFS
- OS Layer: Android 2.x

---

## Key Explorations

- MTD partition mapping
- Bootloader chain analysis
- USB auto-mount behavior
- Permission model study
- SD vs SDHC hardware limitations

---

## Screenshots

![MTD Partitions](snapshots/mtd-partitions.jpg)
