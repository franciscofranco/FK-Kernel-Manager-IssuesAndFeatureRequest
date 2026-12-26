# Privacy Policy: Franco Kernel Manager

> **Canonical policy:** The authoritative version of this privacy policy is published at [https://franciscoandroid.com/franco-kernel-manager/privacy](https://franciscoandroid.com/franco-kernel-manager/privacy). This file is a synchronized mirror kept in the issue tracker repository.

- Policy URL: https://franciscoandroid.com/franco-kernel-manager/privacy
- Developer: Francisco Franco
- Privacy contact: [franciscofranco.1990@gmail.com](mailto:franciscofranco.1990@gmail.com)
- Date of this version: December 26, 2026

---

This policy is for the Android app Franco Kernel Manager (`com.franco.kernel`).

## Short version

**For version 8.0 (coming soon):** The app has no account, no ads, no analytics, and no crash SDKs. The developer has no server for this app and receives no data from it. The app connects to the internet only to reach web addresses that you add or tap.

## Version 7.0.48 (current Google Play release)

Version `7.0.48` is the legacy release currently live on Google Play. It has no account and no ads, and it does not upload your kernel settings, profiles, or battery history to a developer server. However, **`7.0.48` includes Firebase Crashlytics** for crash reporting. **Version 8.0 (coming soon) removes Firebase Crashlytics completely** and relies only on Google Play Store crash reporting.

The sections below describe the behavior and architecture of **version 8.0 (coming soon)**.

## Data that stays on your phone

The app reads this data to do its work. The app does not send it to the developer or to another company.

| Data | Why | Where it stays |
|---|---|---|
| Package name and activity name of the app in front | To apply your per-app profile and to end it when you leave that app. Only after you accept the disclosure in the app. | In memory |
| The apps that you assign to a profile, and your profiles | To know which profile belongs to which app | App storage |
| List of apps with a launcher icon | To show the Per-app profiles list | In memory |
| Battery use for each app, and the list of packages | To show battery statistics. Only with root, through optional Shizuku, or after you give the permission by adb. | In memory |
| App in front, when the frames-per-second row is on in the performance monitor | To measure that app. Only with root or optional Shizuku, and after you start the monitor. | In memory |
| Battery level, charge current, screen on and off times, and Smart Charging settings/state | To show the Battery monitor and manage optional Smart Charging controls | App storage |
| Light sensor value | To turn high brightness on and off, if you turn on Auto | In memory |
| CPU, GPU, memory, kernel, process, and wakelock values | To show and change kernel settings | In memory. Values that you choose to apply at boot stay in app storage. |
| Kernel log, previous-boot crash logs (`pstore`/`ramoops`/`last_kmsg`), and process list | To show them when you open those screens | In memory |
| Partition backups, flash logs, and settings backups | You ask for them. They hold images and values of your phone. | App storage on this phone |

The Per-app features set Wi-Fi, location mode, and battery saver only as you choose in a profile. The app reads whether location is on. It does not read your location.

## Data that leaves your phone, and only by your action

| When | What goes | To whom |
|---|---|---|
| You add a kernel link, open a changelog, or download a kernel | The web request. It holds the address, your IP address (as for any web request), and this text: app version, Android version, and device code name, for example `FKM/8.0.0 Android/12 (blueline)`. | The server of that link. You choose it. The developer does not run or control it. |
| You turn on the daily check for new kernels | The same request, for the kernel links that you added, about once a day | The same servers |
| You tap Share on a governor profile, a script, a kernel JSON file, or a Battery monitor report | That text or file | The app that you choose |
| You export a settings backup (`fkm_settings_backup.json`) via Android's document picker (SAF) | That JSON file only. Partition backups stay in the app folder (copy them off-device with `adb pull`), and kernel logs save to `<external files>/dmesg_logs/dmesg-<date>.log` without a folder picker. | Only the app or folder that you choose |
| You tap Send feedback | The text that you write | Your mail app, and then the developer. The developer uses it to reply. |
| You rate the app from the in-app prompt | Your rating and review | Google Play, under the Google Play terms |

All kernel requests use HTTPS. The app refuses a redirect from HTTPS to HTTP.

Links on the Info screen open in your browser. That site has its own policy.

## Accessibility service

The app uses the Android accessibility service only to find the app in front for Per-app profiles. It reads the package name and the activity name of a window. It does not read the content of the screen, what you type, or your passwords. It sends nothing off the phone. It does nothing until you accept the disclosure in the app. You can turn it off at any time in Android Settings.

## Usage access

For a user who does not want the accessibility service, the app can read Android usage events each second while the screen is on, for the same purpose. It does this only after you accept the disclosure in the app and give usage access in Android Settings. It sends nothing off the phone.

## Optional Shizuku integration

If you do not have root access, you can optionally install and grant permission to Shizuku (`moe.shizuku.privileged.api`) so the app can run strictly read-only local diagnostic commands on your device (used for battery statistics, UID-to-package lookup, read-only `/proc` and `/sys` monitoring, process list, PerfMon overlay including FPS via `dumpsys`, and the CPU temperature Quick Settings tile). The app declares a `<queries>` entry for `moe.shizuku.privileged.api` and the `rikka.shizuku.ShizukuProvider` provider (guarded by `android.permission.INTERACT_ACROSS_USERS_FULL`).

The Shizuku helper runs commands directly without a shell interpreter and accepts only an explicit **10-executable read-only allowlist**:

- `dumpsys` — restricted to `batterystats` (with `--charged`, `--checkin`, or `--unplugged`), `activity activities`, `window`, `power`, `SurfaceFlinger --list` / `--latency`, and `gfxinfo <pkg> framestats`
- `pm` (`pm list packages`)
- `getprop`
- `uname`
- `cat` on `/proc/` and `/sys/` paths — blocking `/proc/kmsg`, `/sys/kernel/debug`, `/sys/kernel/tracing`, `/sys/firmware`, and sensitive `/proc/{self,thread-self,<pid>}` segments `root`, `cwd`, `exe`, `fd`, `fdinfo`, `map_files`, `environ`, `mem`, `maps`, `pagemap`, `syscall`, `attr`, and `ns` (including under `task/<tid>`); `cmdline` is **not** blocked
- `test -e`
- `ls -1`
- `ps`
- `df`
- `logcat -d` (`dmesg` and `pstore` crash logs require root)

It has no write capability, no telemetry, and sends nothing off your device.

## Root

Most features need root access, which you set up and grant yourself. With root, the app can change kernel and system settings, and it can write partitions when you ask for a flash or a restore. The app does not root your phone.

## Children

The app is a tool for advanced users. It is not made for children.

## Sale and sharing

The developer does not sell data. In version 8.0 (coming soon), the developer does not share data with other companies because the developer receives none; live version 7.0.48 uses Firebase Crashlytics solely for crash reporting, as noted above.

## Security

Data on the phone stays in the private storage of the app or in its app folder on your phone. Android backup of app data is off. Web requests use HTTPS.

## Keep and delete

In version 8.0 (coming soon), the developer holds no data from the app and has nothing to delete, other than a mail that you send. In live version 7.0.48, crash reports are handled by Firebase Crashlytics. A mail stays until you ask for its removal at the contact above.

To delete data on your phone: clear the storage of the app in Android Settings, or uninstall the app. Backups in the app folder go away with the app.

## Changes

A new version of this policy has a new date on this page.

## Contact

Francisco Franco  
[franciscofranco.1990@gmail.com](mailto:franciscofranco.1990@gmail.com)
