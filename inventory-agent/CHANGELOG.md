# Changelog

## 1.4.8

- No changes to the agent; this release only changes the Inventory server.

Release notes: https://github.com/Commifreak/inventory/releases/tag/v1.4.8

## 1.4.7

- Identify the disk of an error reliably across restarts ([#161](https://github.com/Commifreak/inventory/pull/161))
- Treat built-in card readers as removable disks ([#157](https://github.com/Commifreak/inventory/pull/157))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v1.4.7

## 1.4.6

- Run an internet speed test on demand ([#155](https://github.com/Commifreak/inventory/pull/155))
- Show the link speed of network adapters ([#154](https://github.com/Commifreak/inventory/pull/154))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v1.4.6

## 1.4.5

- Fix a false display collection problem on non-English Windows ([#153](https://github.com/Commifreak/inventory/pull/153))
- Do not report an agent update interrupted by a shutdown as failed ([#152](https://github.com/Commifreak/inventory/pull/152))
- Update a newly installed agent before its first report ([#151](https://github.com/Commifreak/inventory/pull/151))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v1.4.5

## 1.4.4

- No changes to the agent; this release only changes the Inventory server.

Release notes: https://github.com/Commifreak/inventory/releases/tag/v1.4.4

## 1.4.3

- No changes to the agent; this release only changes the Inventory server.

Release notes: https://github.com/Commifreak/inventory/releases/tag/v1.4.3

## 1.4.2

- Recognise old hard disks that report no rotation rate ([#147](https://github.com/Commifreak/inventory/pull/147))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v1.4.2

## 1.4.1

- Read RAID checks of Ubuntu's mdcheck script ([#138](https://github.com/Commifreak/inventory/pull/138))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v1.4.1

## 1.4.0

- Show unreadable SMART values and smartctl errors as data collection problems ([#136](https://github.com/Commifreak/inventory/pull/136))
- Name power button shutdowns in the power history ([#133](https://github.com/Commifreak/inventory/pull/133))
- Name Windows Update and sign-in screen restarts correctly in the power history ([#131](https://github.com/Commifreak/inventory/pull/131))
- Report Defender detections at every check-in ([#130](https://github.com/Commifreak/inventory/pull/130))
- Show a power history of starts, sleeps and shutdowns ([#128](https://github.com/Commifreak/inventory/pull/128))
- Show the Smart App Control state of Windows 11 devices ([#127](https://github.com/Commifreak/inventory/pull/127))
- Detect and turn off web results of the new Windows search ([#126](https://github.com/Commifreak/inventory/pull/126))
- Hide empty default values from the Windows autostart list ([#123](https://github.com/Commifreak/inventory/pull/123))
- Keep NVMe disks whose drive reports an invalid counter ([#122](https://github.com/Commifreak/inventory/pull/122))
- Fix display sizes, placeholder serials and phantom displays ([#121](https://github.com/Commifreak/inventory/pull/121))
- Show the signed-in user in the "new device enrolled" alert ([#119](https://github.com/Commifreak/inventory/pull/119))
- Show connected displays on the device overview ([#118](https://github.com/Commifreak/inventory/pull/118))
- Group the policies by area and sort them by name ([#116](https://github.com/Commifreak/inventory/pull/116))
- Add policies for file extensions, hidden files, Explorer start page and Start web search ([#115](https://github.com/Commifreak/inventory/pull/115))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v1.4.0

## 1.3.0

- List USB sticks and memory cards as volumes ([#114](https://github.com/Commifreak/inventory/pull/114))
- Show the real number of command timeouts on Seagate disks ([#113](https://github.com/Commifreak/inventory/pull/113))
- Show the installer dialogs in the Windows display language ([#112](https://github.com/Commifreak/inventory/pull/112))
- Make agent self-updates more robust on Windows ([#106](https://github.com/Commifreak/inventory/pull/106))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v1.3.0

## 1.2.0

- Do not report a fast startup re-application on devices without hibernation ([#96](https://github.com/Commifreak/inventory/pull/96))
- Report the right-click menu by the key that still works on most devices ([#95](https://github.com/Commifreak/inventory/pull/95))
- Keep the full right-click menu working after the November 2026 update ([#94](https://github.com/Commifreak/inventory/pull/94))
- Battery percentage policy takes effect right away ([#93](https://github.com/Commifreak/inventory/pull/93))
- Treat the phone panel in Start as not applicable without Phone Link ([#92](https://github.com/Commifreak/inventory/pull/92))
- Apply changed policies within a minute instead of at the next check-in ([#91](https://github.com/Commifreak/inventory/pull/91))
- Show whether Windows starts the 2023-signed boot manager ([#88](https://github.com/Commifreak/inventory/pull/88))
- Show policy settings as clear states: On/Off, Full/Compact, per user ([#83](https://github.com/Commifreak/inventory/pull/83))
- Show firmware without Secure Boot keys as a hint instead of an error ([#82](https://github.com/Commifreak/inventory/pull/82))
- Manage enforced settings as policies: global, per area and per device ([#81](https://github.com/Commifreak/inventory/pull/81))
- Let areas enforce the battery percentage and hide the Start mobile device panel ([#72](https://github.com/Commifreak/inventory/pull/72))
- Let areas enforce Windows fast startup off and the full context menu ([#69](https://github.com/Commifreak/inventory/pull/69))
- Show whether Windows still writes the boot diagnostics log ([#68](https://github.com/Commifreak/inventory/pull/68))
- Name switched-off boot diagnostics as the reason for missing boot measurements ([#67](https://github.com/Commifreak/inventory/pull/67))
- Merge bursts of graphics driver crash reports into one event ([#65](https://github.com/Commifreak/inventory/pull/65))
- Explain when Windows stopped recording boots ([#64](https://github.com/Commifreak/inventory/pull/64))
- Fix VRAM size and Adrenalin version of AMD graphics cards ([#63](https://github.com/Commifreak/inventory/pull/63))
- Alert on graphics driver crashes ([#61](https://github.com/Commifreak/inventory/pull/61))
- Show graphics cards with VRAM and driver version ([#60](https://github.com/Commifreak/inventory/pull/60))

Release notes: https://github.com/Commifreak/inventory/releases/tag/v1.2.0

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
