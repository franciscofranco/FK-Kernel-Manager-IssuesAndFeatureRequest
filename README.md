# Franco Kernel Manager — Issues & Feature Requests

Official public issue tracker and feature-request repository for **Franco Kernel Manager 8.0** (`com.franco.kernel`).

## Links

- **Google Play:** [Franco Kernel Manager on Google Play](https://play.google.com/store/apps/details?id=com.franco.kernel)
- **Official Site & Guides:** [franciscoandroid.com/franco-kernel-manager](https://franciscoandroid.com/franco-kernel-manager)
- **What's New in 8.0:** [Franco Kernel Manager 8.0 Walkthrough & Migration Guide](https://franciscoandroid.com/articles/franco-kernel-manager-8-0)
- **8.0 Changelog:** [Franco Kernel Manager 8.0 Changelog](https://franciscoandroid.com/franco-kernel-manager/changelog)
- **Privacy Policy:** [franciscoandroid.com/franco-kernel-manager/privacy](https://franciscoandroid.com/franco-kernel-manager/privacy) (repo mirror: [`PRIVACY_POLICY.md`](PRIVACY_POLICY.md))

## Free Interactive Tools

- [zRAM Calculator](https://franciscoandroid.com/franco-kernel-manager/zram-calculator)
- [Charging Wattage Calculator](https://franciscoandroid.com/franco-kernel-manager/charging-wattage-calculator)
- [Root Partition Checker](https://franciscoandroid.com/franco-kernel-manager/root-partition-checker)

## Technical Guides

- [How to Read Android Kernel Logs (`dmesg`, `pstore` & Crash Logs)](https://franciscoandroid.com/articles/read-android-kernel-logs-dmesg-pstore-crash-logs)
- [KernelSU, APatch & Magisk Guide for Franco Kernel Manager](https://franciscoandroid.com/articles/franco-kernel-manager-kernelsu-apatch-magisk-guide)
- [Using Franco Kernel Manager with Shizuku (Without Root)](https://franciscoandroid.com/articles/franco-kernel-manager-shizuku-without-root)
- [Smart Charging & Bypass Charging on Android](https://franciscoandroid.com/articles/smart-charging-bypass-charging-android)
- [Battery Monitor Without Root](https://franciscoandroid.com/articles/franco-kernel-manager-battery-monitor-without-root)
- [Backing Up & Restoring `boot`, `init_boot`, and `dtbo` Partitions](https://franciscoandroid.com/articles/android-backup-restore-boot-init-boot-dtbo-partitions)

## Reporting a Path or Bug

When opening an issue for a missing sysfs path, wrong reading, or bug in **8.0+**, please include:

- **FKM version:** app version from Settings (e.g., `8.0.0`)
- **Device:** manufacturer, model, and codename
- **SoC:** chipset / platform
- **Android version:** OS version and ROM
- **Root manager & version:** Magisk, KernelSU, APatch (or Shizuku / unrooted)
- **Kernel name & version:** from Settings or `uname -r`
- **Exact sysfs path:** full path, current value, and expected behavior
- **Relevant log snippet:** `dmesg`, `pstore`, or `logcat` excerpt if applicable
