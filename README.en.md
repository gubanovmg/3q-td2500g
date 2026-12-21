# 3Q Shell TD2500G-SM · Intel 64 BIOS

[Русский](README.md) · **English**

## What this firmware does

The Intel Atom D2500 supports 64-bit operation, but the stock BIOS on some 3Q Shell systems restricts it during startup. A 32-bit OS can run normally on these systems while a 64-bit bootloader may stop before the OS starts.

`TD2500G.ROM` is a modified AMI Aptio V01.06 firmware image for the **3Q TD2500G-SM rev. 1.3**. The patch changes two branches in the CpuPei processor initialization module. The BIOS skips writes to MSR `0x122`, allowing the CPU to report Intel 64 support and boot an x86-64 operating system.

**Skip the BIOS update if a 64-bit OS already boots.** The patch does not add an Intel GMA 3600 driver. Compatibility with a particular OS depends on its hardware requirements and drivers.

## BIOS update

[Download TD2500G.ROM · 2 MiB](https://raw.githubusercontent.com/gubanovmg/3q-td2500g/main/TD2500G.ROM)

> **Limited compatibility.** This image was tested on a 3Q TD2500G-SM rev. 1.3 with an Atom D2500, AMI Aptio V01.06 dated March 1, 2013 and a GD25Q16(B) chip. The full dump includes identifiers from the original board, including its MAC address. Flashing another unit could duplicate the MAC or prevent it from booting.

1. Check the board markings, revision, BIOS version and chip. Record your BIOS settings. Ensure stable power and have a way to restore the chip with an external SPI programmer.
2. Read the original firmware twice with a compatible utility or programmer. Compare the dumps, save a backup separately and check the SHA-256 values against the table below. **Stop if the two reads differ or any checksum fails.**
3. Copy the verified `TD2500G.ROM` to the root of an MBR-partitioned FAT32 USB drive. Keep the filename unchanged.
4. Enter BIOS Setup. Under **Advanced**, set **Force BIOS Recovery Mode → Enabled** and press **F4 → Save & Reset**.
5. If Setup appears again, select **Recovery**. Make sure the BIOS recognizes the file and completes validation successfully.
6. The tested configuration had **Boot Block Update**, **Main Block Update** and **Reset NVRAM** enabled. The last option clears your settings. An interrupted Boot Block update can disable Recovery.
7. Confirm the update. Keep power and USB connected until **Completed** appears. Follow the recovery utility’s restart instructions.
8. Verify **EM64T / Intel 64 → Supported**, disable **Force BIOS Recovery Mode** and restore your boot settings. You can now boot installation media for a 64-bit OS that supports Legacy BIOS.

## Optional · RR loader for DSM

[Download RR 26.9.0 for DVA3221 · 1.2 GiB](https://github.com/gubanovmg/3q-td2500g/releases/download/v1.0/3q-rr-26.9.0.img.zip)

Skip this section for other operating systems. The archive contains the loader without DSM installed.

1. Verify the archive’s SHA-256 and extract it. Write the `.img` file to the boot device with a disk imaging utility. **This erases the selected device.**
2. Connect Ethernet and a blank SATA HDD or SSD for DSM. Disconnect drives containing valuable data. Choose **Legacy USB-HDD → Configure loader**.
3. On a trusted local network, open `http://IP:7681` using the address on the screen. If a shell prompt appears, enter `menu.sh`.
4. Check the **DVA3221 / denverton** profile. For SATA installation, disable **Advanced menu → USB disk as internal disk**.
5. Select **Choose a version → 7.2 → 7.2.2-72806** and check the [DSM file for DVA3221](https://global.synologydownload.com/download/DSM/release/7.2.2/72806/DSM_DVA3221_72806.pat). If the MD5 field contains only zeros, enter `a5ec53983ba6a47824a27bc0f1253e73`.
6. Run **Build the loader**, then **Boot the loader**. On subsequent boots, choose **Boot DSM** and keep the boot device connected.
7. Open `http://IP:5000`. Verify that the installer detects the intended blank SATA drive. Stop if no drive appears or the installer offers migration.

Testing reached the DSM web installer. A full SATA installation has not been verified.

## SHA-256 checksums

| File | SHA-256 |
|---|---|
| Original SPI dump | `63cf9185681a8d17a1aedcc90acfff2948b8203c93cb0849ca826ee6eb801c87` |
| TD2500G.ROM | `cdea1b5c9477ece07c7a3a32405f1e032362291b98ef929dd290420bca4429d1` |
| 3q-rr-26.9.0.img.zip | `6b78cba17177c835cb4129a0d7be45614369fad8d48fa6dbb932e52e73611ad0` |
| 3q-rr-26.9.0.img | `1f39fcd7b9e3a27453c941a5a1c8d7efc8b393b0daaa3b5d62265fff11a98155` |
