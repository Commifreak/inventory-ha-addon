# Changelog

## 1.1.0

- Base the Home Assistant add-on image on Debian 13 ([#58](https://github.com/Commifreak/inventory/pull/58))
- Do not report firmware updates as failed that were applied ([#57](https://github.com/Commifreak/inventory/pull/57))
- Recognise failed firmware updates with fwupd 2.x ([#56](https://github.com/Commifreak/inventory/pull/56))
- Leave services started after boot out of the startup slowdowns ([#55](https://github.com/Commifreak/inventory/pull/55))
- Show the fwupd security level and metadata age with fwupd 2.x ([#53](https://github.com/Commifreak/inventory/pull/53))
- Report Linux firmware via fwupd ([#51](https://github.com/Commifreak/inventory/pull/51))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v1.1.0

## 1.0.1

- Alert when a device enrolls ([#49](https://github.com/Commifreak/inventory/pull/49))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v1.0.1

## 1.0.0

- Show the file name next to localized startup slowdown names ([#45](https://github.com/Commifreak/inventory/pull/45))
- Show the startup slowdowns of the latest slow boot ([#44](https://github.com/Commifreak/inventory/pull/44))
- Show boot performance with the slowest startup items ([#43](https://github.com/Commifreak/inventory/pull/43))
- Show the configured time servers on the overview ([#42](https://github.com/Commifreak/inventory/pull/42))
- Add an optional alert for newly installed software ([#41](https://github.com/Commifreak/inventory/pull/41))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v1.0.0

## 0.6.2

- Keep RAID check history and disk error events across reboots ([#39](https://github.com/Commifreak/inventory/pull/39))
- Show the next scheduled RAID check ([#36](https://github.com/Commifreak/inventory/pull/36))
- Warn early on RAID member read errors and md bad blocks ([#35](https://github.com/Commifreak/inventory/pull/35))
- Mark all disks of a root file system on software RAID as system disks ([#34](https://github.com/Commifreak/inventory/pull/34))
- Label IPv6 addresses as temporary, stable, DHCPv6 or static ([#33](https://github.com/Commifreak/inventory/pull/33))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v0.6.2

## 0.6.1

- Read last RAID scrub and logins from the journal of newer systemd ([#32](https://github.com/Commifreak/inventory/pull/32))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v0.6.1

## 0.6.0

- Monitor Linux software RAID: degraded arrays, last scrub and mismatches ([#31](https://github.com/Commifreak/inventory/pull/31))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v0.6.0

## 0.5.2

- Count one disk read error once on Linux and show its sector ([#28](https://github.com/Commifreak/inventory/pull/28))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v0.5.2

## 0.5.1

- Fix empty SATA ports shown as occupied on Linux and name unknown slot types ([#26](https://github.com/Commifreak/inventory/pull/26))
- Show signed-in users and last logins on Linux systems without utmp ([#25](https://github.com/Commifreak/inventory/pull/25))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v0.5.1

## 0.5.0

- Read disks smartctl cannot access via the Windows storage API ([#23](https://github.com/Commifreak/inventory/pull/23))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v0.5.0

## 0.4.1

- No changes to the agent; this release only changes the Inventory server.

Release notes: https://github.com/Commifreak/inventory/releases/tag/v0.4.1

## 0.4.0

- Alert when disks count unexpected power losses ([#8](https://github.com/Commifreak/inventory/pull/8))
- Monitor the reserve blocks of SATA SSDs ([#7](https://github.com/Commifreak/inventory/pull/7))
- Show memory vendor names instead of JEDEC codes ([#5](https://github.com/Commifreak/inventory/pull/5))
- Show the wear of SATA SSDs and alert on it ([#3](https://github.com/Commifreak/inventory/pull/3))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v0.4.0

## 0.3.1

- Inventory agent 0.3.1, see https://github.com/Commifreak/inventory/releases/tag/v0.3.1

## 0.3.0

- Inventory agent 0.3.0, see https://github.com/Commifreak/inventory/releases/tag/v0.3.0

## 0.2.0

- Inventory agent 0.2.0, see https://github.com/Commifreak/inventory/releases/tag/v0.2.0

## 0.1.1

- Inventory agent 0.1.1, see https://github.com/Commifreak/inventory/releases/tag/v0.1.1

## 0.1.0

- First release of the Inventory Agent add-on.
