# 3Q Shell TD2500G-SM · Intel Atom D2500

[Русский](README.md) · **English**

| Download | Purpose |
|---|---|
| [TD2500G.ROM](TD2500G.ROM) · 2 MiB | Patched AMI V01.06 firmware that enables Intel 64 |
| [3q-rr-26.9.0.img.zip](https://github.com/gubanovmg/3q-td2500g/releases/download/v1.0/3q-rr-26.9.0.img.zip) · 1.2 GiB | Legacy USB-HDD image with RR 26.9.0 configured for DVA3221 |

Open the ROM on GitHub and click **Download raw file**. Download the file named `3q-rr-26.9.0.img.zip` from the [release](https://github.com/gubanovmg/3q-td2500g/releases/tag/v1.0). The **Source code** archive does not include RR.

## 1. Flash the BIOS

**If Linux already boots in x86_64 mode, skip to [the loader](#rr).** Check with `uname -m` in Linux.

Tested on one 3Q Shell Q3-L6-B-WV-EU-054D-TD2500G8M-V1.0 with a **3Q TD2500G-SM rev. 1.3** board, Atom D2500, AMI Aptio V01.06 dated March 1, 2013 and a 2 MiB GD25Q16(B) SPI chip.

> This is a full dump from one unit. It contains device identifiers, including its MAC address. Flashing another unit could duplicate the MAC or brick the board. A failed Boot Block update can disable Recovery itself. Stop if your original SHA-256 differs. Have a verified backup and a way to restore the SPI chip with an external programmer before proceeding.

### Preparation

1. Confirm the physical board marking, revision, BIOS version and SPI chip. Photograph the BIOS settings, especially SATA mode and boot order. Disconnect data drives and ensure stable power.
2. Boot a compatible live Linux system with `flashrom`. Use 32-bit Linux if Intel 64 is still disabled. Read the SPI chip twice into an empty directory. On the tested unit, reading required adding `iomem=relaxed` to the live Linux kernel command line for that boot only.

```sh
sudo flashrom -p internal -r original.bin &&
sudo flashrom -p internal -r second.bin &&
cmp original.bin second.bin &&
sha256sum original.bin
```

3. Proceed only if both reads succeed, the two files match and the original hash matches the table. Save `original.bin` to a separate drive, verify the copy and disconnect it. On macOS, check the downloaded firmware with `shasum -a 256 TD2500G.ROM`.

| File | SHA-256 |
|---|---|
| Original SPI | `63cf9185681a8d17a1aedcc90acfff2948b8203c93cb0849ca826ee6eb801c87` |
| TD2500G.ROM | `cdea1b5c9477ece07c7a3a32405f1e032362291b98ef929dd290420bca4429d1` |

4. Prepare an MBR USB stick with a FAT32 partition. In macOS Disk Utility, choose **View → Show All Devices**, select the USB device and choose **Erase → MS-DOS (FAT) → Master Boot Record**. This erases the entire selected device. Name the volume `Q3BIOS`.
5. Copy the file to the FAT32 root under the exact name `TD2500G.ROM`. On the Mac, run these commands from the download directory.

```sh
cp TD2500G.ROM /Volumes/Q3BIOS/TD2500G.ROM &&
cmp TD2500G.ROM /Volumes/Q3BIOS/TD2500G.ROM &&
diskutil eject /Volumes/Q3BIOS
```

### AMI Recovery

1. Connect the firmware USB stick and a keyboard. Leave all other storage disconnected. Enter BIOS Setup at power-on.
2. Under **Advanced**, find the screen that requests `TD2500G.ROM`. Set **Force BIOS Recovery Mode → Enabled**, then use **F4 → Save & Reset**.
3. If Setup appears again, open the new **Recovery** entry to continue. This happened on the tested unit. Stop if the file is missing or validation fails.
4. The tested unit had **Boot Block Update**, **Main Block Update** and **Reset NVRAM** enabled. The last option clears your settings. Confirm only after the firmware check succeeds.
5. Keep power and USB connected until **Completed** appears. Follow the recovery utility's restart instructions. Remove the stick after the update with the computer powered off.
6. Verify **EM64T / Intel 64 → Supported**, **Force BIOS Recovery Mode → Disabled**, **AHCI** and **Legacy USB-HDD** boot. Save the settings. Booting 64-bit RR in the next section confirms that Intel 64 works.

<a id="rr"></a>
## 2. Write and boot RR

1. Download the ZIP linked above. On macOS open Terminal in the download directory. Verify the archive, extract it and verify the image. Stop if either checksum fails.

```sh
echo '6b78cba17177c835cb4129a0d7be45614369fad8d48fa6dbb932e52e73611ad0  3q-rr-26.9.0.img.zip' | shasum -a 256 -c - &&
unzip 3q-rr-26.9.0.img.zip &&
echo '1f39fcd7b9e3a27453c941a5a1c8d7efc8b393b0daaa3b5d62265fff11a98155  3q-rr-26.9.0.img' | shasum -a 256 -c -
```

2. Disconnect unrelated storage. Connect a USB stick of at least 4 GB. The tested stick was a 16 GB Kingston. **Writing the image erases the stick.** In [balenaEtcher](https://etcher.balena.io/), choose **Flash from file**, select the extracted `.img` and click **Select target**. Check the model and capacity, click **Flash!** and wait for verification. If macOS offers to initialize the disk, choose **Ignore**.
3. With the 3Q powered off, connect the boot stick, Ethernet and only a blank SATA HDD or SSD for DSM. Disconnect old NAS drives containing data. Choose **Legacy USB-HDD** and the stick in the boot menu. Keep the stick connected for future boots.
4. Choose **Configure loader**. Note the displayed IP and open `http://IP:7681` with the actual address. Safari worked on macOS. If you see a shell prompt, enter `menu.sh`. Use a trusted local network only.
5. The image includes **DVA3221**, **denverton**, `nomodeset`, `modprobe.blacklist=gma500_gfx` and `usbasinternal=true`. For SATA installation, disable **Advanced menu → USB disk as internal disk**. RR detected a second 64 GB SanDisk USB stick in testing, but the DSM installer did not accept it as an internal drive.
6. Choose **Choose a version → 7.2 → 7.2.2-72806**. Check the [Synology PAT for DVA3221](https://global.synologydownload.com/download/DSM/release/7.2.2/72806/DSM_DVA3221_72806.pat). If MD5 contains only zeros, enter `a5ec53983ba6a47824a27bc0f1253e73`. This was calculated from the downloaded test file. Zeros disable verification.
7. Select **Build the loader**, wait for success and choose **Boot the loader** or **Boot DSM** from the boot menu. Open `http://IP:5000`. If the IP changed, check the router's DHCP leases. Verify the target model and capacity before installing. Stop if DSM offers migration, reports no drives or lists a disk containing data you need.

**Verified on the 3Q with 2 GB RAM** — x86_64 boot, Ethernet, RR build and access to the DSM installer. A full SATA installation has not been verified. This is the pre-build loader image without DSM installed.
