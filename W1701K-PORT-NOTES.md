# Gemtek / Quantum Fiber W1701K: handoff notes for an OpenWrt 25.12 port

Written 2026-11-27 from a hands-on install session on one W1701K. Purpose: give a
fresh Claude Code session (or a human) everything learned, so the port to an
OpenWrt `openwrt-25.12` fork can start without redoing the investigation.

Every fact is tagged by where it came from:

- **[observed]** seen on the actual unit over serial during the session
- **[image]** read out of the released firmware binaries or the installer repo
- **[source]** read from the ImmortalWrt W1701K commit diff (file in this folder)
- **[web]** from forum posts, pull requests, changelogs; not independently checked
- **[unverified]** inference or plan; treat as a hypothesis

Companion files delivered with these notes:

| File | What it is |
| --- | --- |
| `immortalwrt-d4561d9-w1701k-ubi.patch` | The ImmortalWrt commit that adds W1701K UBI support (the template for the port) |
| `w1701k-ubi-running-dt-dump.txt` | Device tree of the firmware currently installed on the unit |
| `uboot-tftp-chunks.sh` | Helper that splits a large image for the stock bootloader's broken TFTP client |

---

## 1. Goal and ground rules

Goal: add `gemtek_w1701k-ubi` to a fork of official OpenWrt, branch `openwrt-25.12`,
producing a `sysupgrade.itb` the unit accepts from its current install.

Ground rules:

1. **Keep the board name `gemtek,w1701k-ubi` and `DEVICE_COMPAT_VERSION := 2.0`.**
   The installed system identifies as exactly that **[image]**. Any other name or
   compat version makes `sysupgrade` refuse the image unless forced.
2. **Keep the flash layout byte-for-byte** (section 3). The installed chainloader
   and the stock bootloader both depend on it.
3. **Do not port the regulatory-database patches** from the ImmortalWrt tree
   (section 8). They are unrelated to board support.
4. Follow the file names and structure the 25.12 branch already uses for the
   W1700K rather than the ImmortalWrt names. The trees name things differently
   (section 7).
5. Keep the serial console attached while testing. Network recovery at
   bootloader level does not exist on this hardware (section 5).

---

## 2. Hardware

From the commit message **[source]** unless tagged otherwise:

| Item | Detail |
| --- | --- |
| SoC | Airoha AN7581 |
| RAM | 2 GB (ESMT M16U8G16512A). Stock U-Boot reports DRAM 0x80000000 + 0x80000000 **[observed]** |
| Flash | 512 MB SPI-NAND, Winbond 25N04KV. 128 KiB erase blocks, 2048-byte pages **[observed]** |
| Ethernet | 2x 2.5GBASE-T, each through an Airoha EN8811H PHY. No use of the SoC's internal MT7530 switch ports |
| Wi-Fi | MT7996, tri-band (BE19000), on PCIe0 in x2 mode, with PCIe2 also enabled |
| Fan | One, behind a Nuvoton hwmon chip on I2C0 address 0x2e. Device tree binds it as `nuvoton,nct7802`; the commit message calls the chip NCT7511Y |
| LEDs | One multi-colour status LED: green GPIO 17, blue GPIO 19, red GPIO 29, white GPIO 20, all active low |
| Button | Reset, GPIO 0, active low, `KEY_RESTART` |
| USB | None |
| Power | Mains supply board inside the case **[web]**. An open, plugged-in unit has exposed mains voltage |
| UART | 115200 8N1, 3.3 V logic **[observed]**. 5-pin header, order TX, GND, VCC (3.3 V, leave unconnected), unused, RX **[web]** |

Ethernet wiring as described by the device tree **[image]**, **[source]**:

| MAC | PHY (MDIO address, decimal) | PHY reset GPIO | phy-mode | PCS in the 6.18 tree |
| --- | --- | --- | --- | --- |
| GDM2 | 15 | 27 | `2500base-x` | `airoha,an7581-pcs-pon` (pcs@1fa08000) |
| GDM4 | 14 | 46 | `2500base-x` | `airoha,an7581-pcs-eth` (pcs@1fa09000) |

Interface naming differs between the two sources:

- Commit `d4561d9` **[source]**: GDM2 is `wan` (MAC from `wan_mac`), GDM4 is `lan1`
  (MAC from `lan_mac`), and `02_network` sets LAN `lan1`, WAN `wan`.
- Installed build **[image]**: GDM2 is `lan1`, GDM4 is `lan2`, and both take the
  `lan_mac` base cell. The installed build is from a later revision of that tree.

Pick one scheme deliberately. Which physical jack is which was not established
in the session.

Wi-Fi details **[source]**: calibration EEPROM comes from the `factory` UBI volume,
offset 0, length 0x1e00. Band MACs are `lan_mac` + 1 (2.4 GHz), + 2 (5 GHz),
+ 3 (6 GHz). The node carries `airoha,npu` and `airoha,eth` phandles, and the NPU
loads `airoha/en7581_MT7996_npu_rv32.bin` and `airoha/en7581_MT7996_npu_data.bin`
**[image]**.

---

## 3. Flash layout ("layout 2.0", compat version 2.0)

Partition table **[image]**, **[source]**. Identical in the chainloader's device tree
and the Linux device tree:

| Label | Offset | Size | Notes |
| --- | --- | --- | --- |
| `vendor` | 0x00000000 | 0x00600000 | Stock bootloader, its environment, factory data. Read-only. **Never write here** |
| `chainloader` | 0x00600000 | 0x00100000 | FIT image holding U-Boot. Read-only in Linux |
| `ubi` | 0x00700000 | 0x1b700000 | `compatible = "linux,ubi"`. 3512 erase blocks **[observed]** |
| `reserved_bmt` | 0x1be00000 | 0x04200000 | Vendor bad-block pool, 66 MiB (528 blocks). Read-only |

UBI volumes, as created by the installer script **[image]**:

| Vol | Name | Type / size | Contents |
| --- | --- | --- | --- |
| 0 | `ubootenv` | dynamic, 126976 bytes | Chainloader environment |
| 1 | `ubootenv2` | dynamic, 126976 bytes | Redundant copy |
| 2 | `factory` | static, 0x10000 bytes | Calibration and identity blob, format below |
| 3 | `recovery` | dynamic, size of the image | `initramfs-recovery.itb` |
| - | `fit` | created by sysupgrade | Production FIT (kernel, DTB, squashfs) |
| - | `rootfs_data` | created by sysupgrade | Overlay |

`factory` volume format **[image]** (matches the nvmem layout in the device tree):

| Offset | Length | Content |
| --- | --- | --- |
| 0x0000 | 0x1e00 | MT7996 EEPROM |
| 0x5000 | 6 | WAN MAC, raw bytes |
| 0x6000 | 6 | LAN MAC, raw bytes (`mac-base`) |
| 0x7000 | variable | `fan_id`, ASCII |
| 0x8000 | variable | Serial number, ASCII (starts with `W1701K`) |

Where that data originally lives in `vendor` **[image]**: a text block ("DSD") at
0x400000, length 0x1000, with `wan_mac=`, `lan_mac=`, `fan_id=`, `serial_number=`
lines; and the MT7996 EEPROM at 0x405000, which starts with the chip ID 0x7990.
The installer searches up to four erase blocks forward from 0x405000 for that
value. The originals are still in `vendor`; a backup of that 6 MiB partition
preserves them.

Kernel command line in the device tree **[source]**:
`console=ttyS0,115200 earlycon ubi.block=0,fit root=/dev/fit0 rootwait`

sysupgrade metadata of the installed image **[image]**: `compat_version` 2.0,
supported device `gemtek,w1701k-ubi`, compat message "Partition table has been
changed to cooperate with the vendor bootloader with regard to the BMT/BBT
partition at the end of flash. A reinstall including corrected chainloader is
needed."

---

## 4. Boot chain

1. **Stock U-Boot** (`vendor`): `U-Boot 2014.04-rc1 (Nov 26 2024 - 11:48:51) AXON 2.0`,
   prompt `ECNT>`, 4-second autoboot **[observed]**. Cannot be replaced **[web]**.
   Saved `bootcmd` is now `flash read 0x600000 0x100000 $loadaddr; bootm`.
2. **Chainloader** (`chainloader`): `U-Boot 2026.01-ImmortalWrt-r40164-b76a9fc53a
   (Jul 05 2026 - 09:24:05 +0000)` **[image]**. Shows a boot menu for 3 seconds, then
   runs `boot_production`.
3. **Firmware**: FIT read from UBI volume `fit`, configuration `config-1`.

Chainloader default environment **[image]**:

```
loadaddr=0x81800000
initaddr=0x89000000
ipaddr=192.168.1.1
serverip=192.168.1.10
bootfile=immortalwrt-airoha-an7581-gemtek_w1701k-ubi-initramfs-recovery.itb
installfile=immortalwrt-airoha-an7581-gemtek_w1701k-ubi-initramfs-installer.itb
bootled_pwr=status:red
bootled_rec=status:blue
boot_ubi=ubi part ubi && run boot_production ; run boot_recovery
boot_production=led $bootled_pwr on ; run ubi_read_production && bootm $loadaddr#$bootconf ; led $bootled_pwr off
boot_recovery=led $bootled_rec on ; run ubi_read_recovery ; bootm $initaddr#$bootconf ; led $bootled_rec off
boot_tftp=tftpboot $initaddr $bootfile && bootm $initaddr#$bootconf
boot_installer=tftpboot $initaddr $installfile && bootm $initaddr#$bootconf
bootconf=config-1
bootcmd=boot_ubi
bootdelay=3
bootmenu_0=Run default boot command.=run boot_production
bootmenu_1=Boot system via TFTP.=run boot_tftp ; run bootmenu_confirm_return
bootmenu_2=Boot recovery system from flash.=run boot_recovery ; run bootmenu_confirm_return
bootmenu_3=Boot installer via TFTP.=run boot_installer ; run bootmenu_confirm_return
bootmenu_4=Reboot.=reset
ubi_read_production=ubi read $loadaddr fit && iminfo $loadaddr
ubi_read_recovery=ubi check recovery && ubi read $initaddr recovery
```

Notes on the chainloader:

- The commit's `defenvs/an7581_w1701k_env` says `serverip=192.168.1.2` **[source]**;
  the released binary says `192.168.1.10` **[image]**. Different revisions.
- **It has no working network on the W1701K.** Its device tree enables only `gdm1`
  (the internal switch path) **[source]**, and the binary contains no EN8811H, PCS
  or serdes strings **[image]**. Both TFTP menu entries are therefore dead on this
  board. Not tested on the unit; other owners report ARP timeouts **[web]**.
- No reset-button handling in the default environment **[image]**. Recovery is
  entered only when the production image fails to load, or from the serial menu.
- A new image that loads but hangs in the kernel does **not** trigger the
  fallback. That case needs serial.

---

## 5. Stock U-Boot: what works and what does not **[observed]**

Original environment before the install (for rollback or reference):

```
bootcmd=flash imgread 2048;bootm
bootflag=1
ipaddr=192.168.0.1
serverip=192.168.0.205
loadaddr=0x81800000
fdt_high=0xac000000
bootdelay=4
```

`bdinfo`: relocaddr 0xFFDB7000, sp start 0xFDDB2EA0. RAM from 0x88000000 to
0x8F000000 is free for loading.

`flash` syntax:

```
flash erase [addr] [len]
flash read  [src] [len] *[dst]
flash write [dst] [len] *[src]
flash dumpbmt
```

Quirks:

- **TFTP client stalls about every 150 packets and gives up after 10 timeouts.**
  Nothing larger than roughly 2 MB completes in one transfer. Workaround: split
  into 512 KiB chunks and pull each chunk separately (section 9). 85.6 MiB took
  under 7 minutes that way with `tftptimeout` set to 2500.
- **`source` does nothing.** A valid legacy script image prints
  `## Executing script at ...` and returns. Probably the old 64-bit `ulong` bug in
  script parsing **[unverified]**. Hush `for` loops work and replace it.
- No `setexpr`. `crc32`, `cmp`, `mw`, `md`, `ping`, `tftpboot`, `bootm`, `loady`
  are present.
- `bootm` boots unsigned FIT images from RAM, including one with a separate
  75 MB ramdisk (the installer). Only the default `flash imgread` path enforces
  signatures.
- This loader is the only stage that can use the Ethernet jacks before Linux
  runs. Its log shows `EN8811H initialize OK ! (v1.0.3)`.
- `bootflag` only selects which slot `flash imgread` checks: 0 means 0x600000,
  1 means 0x4600000 **[web]**. The custom `bootcmd` ignores it. Both stock slots
  were inside what is now `ubi` and are gone.

Linux writes to `chainloader` are risky even with the partition unlocked: Linux
does not implement the vendor bad-block remapping that `flash read` uses **[web]**.
Replace the chainloader from `ECNT>` with `flash erase` / `flash write`.

---

## 6. What is installed right now

- ImmortalWrt SNAPSHOT `r40164-b76a9fc53a`, Linux 6.18.37, target `airoha/an7581`,
  profile `gemtek_w1701k-ubi` **[image]**. LuCI answers on 192.168.1.1 **[observed]**.
- Installed with the release tagged `w1701k` ("w1701k ubi2 installer") of
  `ZqinKing/w1700k-ubi-installer`, repo head `3343d565` (2026-07-05) **[image]**.
- Files and SHA-256 **[image]**:

```
ecc104c19f9a0b35e5a95f23050cea754e62bf0fd90f9c6cb808731d22b594f6  ...gemtek_w1701k-ubi-chainload-uboot.itb     (283852 bytes, crc32 1b62a3b5)
30a6b9565e19a9b95d0e0da09f1b2c99690281b19d9f846a8979345ca5a47997  ...gemtek_w1701k-ubi-initramfs-installer.itb (89733304 bytes, crc32 2c0f3c4c)
671ab7f098bce305fac48957fb562019d5bcacd349812c5ced72b35027b1c3a7  ...gemtek_w1701k-ubi-initramfs-recovery.itb  (31326208 bytes, embedded in the installer)
f121223b0e749c88506d40cb0f2a5fa76d4452628e35e4aa3a888b2e5eb73dc4  ...gemtek_w1701k-ubi-squashfs-sysupgrade.itb (35439963 bytes, embedded in the installer)
```

The `recovery` volume therefore holds the ImmortalWrt recovery image above.

Install sequence that worked, from `ECNT>` **[observed]**: pull installer in chunks
to 0x89000000 and check CRC; pull chainloader to 0x88000000 and check CRC; set
`bootcmd` with the `one`/`two` trick; `saveenv`; `flash erase 0x600000 0x100000`;
`flash write 0x600000 0x100000 0x88000000`; read back and `cmp.b`;
`bootm 0x89000000`. The installer's `ubiformat` asked two `y/N` questions on the
first conversion.

---

## 7. Source material for the port

### 7.1 The template commit

`ZqinKing/immortalwrt` commit `d4561d9ada9227155797e7ba083482b60ead3dd2`,
"airoha: add support for Gemtek W1701K", authored by Kenneth Kasilag (hurrian),
committed by zqinking. Parent is a merge of OpenWRT-fanboy's `ubi2` branch.
16 files, +837 / -27. Saved here as `immortalwrt-d4561d9-w1701k-ubi.patch`.
To fetch it yourself:

```
git fetch https://github.com/ZqinKing/immortalwrt d4561d9ada9227155797e7ba083482b60ead3dd2
git show FETCH_HEAD
```

What each file does **[source]**:

| File | Change | Port it? |
| --- | --- | --- |
| `target/linux/airoha/dts/an7581-gemtek-17xx-common.dtsi` | New. Shared W1700K-family tree: aliases, keys, status LEDs, partitions, UBI volumes, factory nvmem layout, NCT7802, PCIe0 + MT7996, PCIe2, NPU, `gdm1` | Yes, mapped onto whatever common file 25.12 has |
| `target/linux/airoha/dts/an7581-w1701k-ubi.dts` | New. GDM2/GDM4 at `2500base-x`, EN8811H PHYs at MDIO 14 and 15, switch ports 1-4 disabled, dummy `gswp1/2_led0_pins`, uart2 and hsuart3 enabled | Yes |
| `target/linux/airoha/image/an7581.mk` | Splits out `Device/gemtek_17xx-common`; adds `Device/gemtek_w1701k-ubi` with `kmod-phy-airoha-en8811h` | Yes |
| `.../base-files/etc/board.d/02_network` | LAN `lan1`, WAN `wan` | Yes, after choosing names |
| `.../base-files/etc/board.d/01_leds` | netdev triggers on the PHY LEDs | Yes; LED sysfs names must match the 6.12 driver |
| `.../base-files/etc/board.d/05_compat-version` | compat 2.0 for the board | Yes |
| `.../base-files/lib/upgrade/platform.sh` | `fit_do_upgrade` for the board | Yes |
| `.../base-files/etc/init.d/airoha_fan` | Adds the board to the NCT7802 fan-curve setup | Yes |
| `target/linux/airoha/base-files/lib/preinit/90_extract_caldata` | Extracts MT7996 EEPROM from `factory` to a firmware file | Maybe. The device tree already supplies the EEPROM through nvmem; find out why both exist |
| `package/boot/uboot-tools/uboot-envtools/files/airoha_an7581` | Adds the board to `ubootenv_add_ubi_default` | Yes |
| `package/boot/uboot-airoha/Makefile` and `patches/999-airoha-add-gemtek-w1701k.patch` | Chainloader variant: defconfig, default env, U-Boot device tree | Optional at first; the unit already has a chainloader |
| `target/linux/airoha/an7581/config-6.18` | `CONFIG_RD_XZ=y` | Check the 6.12 config |
| `package/kernel/mt76/patches/900-wifi-mt76-mt7996-fix-eeprom-valid.patch` | Changes `adie_idx` from 0 to 1 in `mt7996_variant_fem_init`, plus debug prints | Investigate. Looks like a workaround for variant/FEM detection on this board, not an upstreamable fix |
| `package/firmware/wireless-regdb/patches/*` | Regulatory database edits | **No** (section 8) |

The device tree comment worth keeping: the W1701K does not use the integrated
MT7530 switch, but the driver fails to probe without `gswpX_led0_pins`, so dummy
pin groups are defined.

### 7.2 Upstream OpenWrt

- 25.12.5 (1 July 2026) changelog lists the AN7581 chainloader landing in 25.12:
  `887f21e airoha: an7581: add uboot chainloader`, `4729793 uboot-airoha: increase
  the size of reserved_bmt partition`, `aa3a9d8 uboot-airoha: add ethernet node for
  an7581 dtsi`, `ba5b20a uboot-airoha: add switch node for an7581 dtsi` **[web]**.
- W1700K on 25.12 was being backported through pull requests #23061 (BMT
  partition, 528 erase blocks), #22294 (chainloader), #22374 (device support)
  **[web]**. Whether #22374 is in your branch: check, do not assume.
- PR #26296 "airoha: add support for Gemtek XR1710G" (open on 2026-10-30) moves
  shared parts into `an7581-gemtek_w1700k-common.dtsi` and uses "layout 2.0" **[web]**.
- PR #20430 is the older, non-UBI ("legacy") W1701K port. Useful for hardware
  description only **[web]**.
- Official snapshots carried W1700K UBI images only, no W1701K (checked 2026-11-26) **[web]**.
- 25.12 is on Linux 6.12 **[web]**; the template commit targets 6.18.

First commands to run in the fork:

```
git log --oneline origin/openwrt-25.12 -- target/linux/airoha | head -40
ls target/linux/airoha/dts/ | grep -i -E "w1700k|gemtek"
grep -n -i -A25 "w1700k" target/linux/airoha/image/an7581.mk
grep -rn -i "w1700k" target/linux/airoha/an7581/base-files package/boot/uboot-airoha package/boot/uboot-tools
ls target/linux/airoha/an7581/ | grep config
```

---

## 8. Do not carry the regulatory-database patches

The ImmortalWrt tree this firmware was built from carries edits to `wireless-regdb`
**[source]** (files read at commit `d4561d9`):

- `600-custom-change-txpower-and-dfs.patch`, country US: replaces
  `(5150 - 5250 @ 80), (23), AUTO-BW` and `(5250 - 5350 @ 80), (24), DFS, AUTO-BW`
  with `(5150 - 5350 @ 160), (30)`. That drops the DFS requirement on 5250-5350 MHz
  and raises the power limit. It also edits country CN.
- `555-w1700k-fix.patch`, country US: widens `(5730 - 5850 @ 80), (30)` to
  `(5730 - 5895 @ 160), (30)`, removes the 5850-5895 indoor/no-IR rule, and changes
  6 GHz from `(5925 - 7125 @ 320), (12), NO-OUTDOOR, NO-IR` to `(30), NO-OUTDOOR`.

These are very likely in the installed image **[unverified]**. Check on the router
with `iw reg get`. Consequence for the port: with the unmodified database, 6 GHz
is marked no-IR for US, so access-point mode on that band may be unavailable.
Establish that by testing, not by patching the database.

---

## 9. Loading large images through the stock bootloader

Needed whenever a test image must be booted from RAM (the chainloader cannot
fetch anything on this board).

PC side (Arch, wired NIC `$IF`, router cabled directly):

```
sudo ip addr add 192.168.1.10/24 dev $IF && sudo ip link set $IF up
sudo dnsmasq --no-daemon --port=0 --enable-tftp --tftp-root=/srv/tftp --interface=$IF --bind-interfaces
sudo ./uboot-tftp-chunks.sh path/to/image.itb /srv/tftp 0x89000000
```

The script writes chunks named after their load addresses and prints the lines
to paste at `ECNT>`. For the 89733304-byte installer it printed exactly what was
used in the session:

```
setenv serverip 192.168.1.10 ; setenv ipaddr 192.168.1.1
setenv tftptimeout 2500
for h in 89 8a 8b 8c 8d; do for m in 0 1 2 3 4 5 6 7 8 9 a b c d e f; do for l in 0 8; do tftpboot 0x$h$m${l}0000 0x$h$m${l}0000; done; done; done
for m in 0 1 2 3 4 5; do for l in 0 8; do tftpboot 0x8e$m${l}0000 0x8e$m${l}0000; done; done
crc32 0x89000000 0x55938b8
```

Then `bootm 0x89000000`. Paste one line at a time; keystrokes during a transfer
are swallowed. Do not `saveenv` with `tftptimeout` or `autostart` set.

---

## 10. Suggested order of work **[unverified]**

1. Inspect the fork (commands in 7.2). Establish whether W1700K UBI support and
   the AN7581 PCS/serdes support for GDM2/GDM4 exist on 25.12 with Linux 6.12.
   The W1701K needs the same MAC and PCS paths as the W1700K's fast ports, in
   `2500base-x` mode, plus the EN8811H PHY driver and its firmware.
2. Add the device tree. Start from the 25.12 W1700K UBI tree; apply the W1701K
   differences from the template commit. Cross-check every GPIO and address
   against `w1701k-ubi-running-dt-dump.txt`.
3. Add the image recipe, board.d entries, `platform.sh`, envtools entry, fan
   script entry.
4. Build `initramfs-recovery.itb` first and boot it from RAM (section 9). No flash
   writes, so a bad build costs nothing. Check: both Ethernet ports link at 2.5G,
   MACs come from `factory`, `/proc/mtd` and `ubinfo -a` match section 3,
   MT7996 probes on all three bands, fan control works, `fw_printenv` reads the
   chainloader environment.
5. Only then `sysupgrade -n` to the squashfs image from the running system.
6. Decide later whether to rebuild the chainloader from official sources and
   whether to replace the ImmortalWrt image in the `recovery` volume.

Known traps:

- **GPIO 27 is claimed twice in the installed device tree**: as reset for PHY 15
  and by a `lan` LED (`led-6`). The installed tree also has `led-4` to `led-7`
  (GPIO 9, 10, 27, 28), which look inherited from the four-port W1700K. The
  template commit does not have them. Do not copy them.
- PHY reset timing differs: 200000 us assert/deassert in the commit, 10000 and
  20000 us in the installed tree.
- The installed tree's PHY nodes are named `ethernet-phy@14` / `@15` (decimal)
  with `reg` 14 and 15.
- Wi-Fi may need the `adie_idx` workaround. Test without it first and capture
  the mt7996 probe log.
- Interface names: the installed system has `lan1`/`lan2`; the commit has
  `wan`/`lan1`. A config kept across sysupgrade will reference the old names, so
  test with `sysupgrade -n`.

---

## 11. Recovery reference

| Situation | Way out |
| --- | --- |
| New image does not load from `fit` | Chainloader boots the `recovery` volume by itself; then sysupgrade again |
| New image boots but is unreachable | OpenWrt failsafe if it gets that far; otherwise serial, chainloader menu entry 3 ("Boot recovery system from flash") |
| `recovery` volume also bad | Serial, `ECNT>`, chunk-load a recovery image to RAM, `bootm 0x89000000` |
| Chainloader bad | Serial, `ECNT>`, `tftpboot 0x88000000 <chainloader>`, `flash erase 0x600000 0x100000`, `flash write 0x600000 0x100000 0x88000000` |
| `vendor` overwritten | No software recovery known |

Before experimenting, back up `vendor` from the running system:

```
grep vendor /proc/mtd
ssh root@192.168.1.1 'dd if=/dev/mtd0 bs=1M' > w1701k-vendor.bin    # expect 6291456 bytes
```

---

## 12. Links

- Template commit: https://github.com/ZqinKing/immortalwrt/commit/d4561d9ada9227155797e7ba083482b60ead3dd2
- Installer used: https://github.com/ZqinKing/w1700k-ubi-installer/releases/tag/w1701k
- Upstream installer: https://github.com/hurrian/w1700k-ubi-installer
- OpenWrt PR, XR1710G and common device tree: https://github.com/openwrt/openwrt/pull/26296
- OpenWrt PR, legacy W1701K: https://github.com/openwrt/openwrt/pull/20430
- 25.12.5 changelog: https://openwrt.org/releases/25.12/changelog-25.12.5
- Forum thread, W1701K: https://forum.openwrt.org/t/quantum-fiber-w1701k-support/239692
- Forum thread, W1700K: https://forum.openwrt.org/t/quantum-fiber-w1700k-support/222776
- Chinese install guide for this installer: https://nwrt.kuroneko.host/flashdocs/W1701K.html
