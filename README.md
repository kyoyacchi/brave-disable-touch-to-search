# Brave Disable Touch to Search

A small KernelSU module that disables **Touch to Search** in Brave Browser by setting:

```
"contextual_search_enabled":"false"
```

## Requirements

- KernelSU with module support
- Brave Browser installed for the primary Android user

## Install

1. Download the flashable ZIP from [Releases](https://github.com/kyoyacchi/brave-disable-touch-to-search/releases).
2. Open **KernelSU Manager → Modules → Install from Storage** and select the ZIP.

The change is applied once, during installation. Nothing runs at boot. Open Brave at least once before installing, so that its Preferences file exists.

If installation reports that the change was not applied, open Brave once, reboot, and use the module's **Action** button (or install the ZIP again).

## Temporary root

Installing the module while KernelSU is active is enough. The setting stays disabled after a reboot, even if KernelSU is no longer active.

### Without the module

With any root shell, you can apply the change by hand from a terminal app such as Termux (get it from F-Droid). Once the preference is set to `false`, it stays that way.

1. Open Termux and get a root shell:

```
su
```

2. Check the current value:

```
grep -o '"contextual_search_enabled":"[^"]*"' /data/data/com.brave.browser/app_chrome/Default/Preferences
```

3. Force-stop Brave, then disable the feature:

```
am force-stop com.brave.browser
sed -i 's/"contextual_search_enabled":"true"/"contextual_search_enabled":"false"/g' /data/data/com.brave.browser/app_chrome/Default/Preferences
```

4. Run the check from step 2 again. The expected result is:

```
"contextual_search_enabled":"false"
```

## What it does

- Force-stops Brave before editing its preferences.
- Changes every exact occurrence of `"contextual_search_enabled":"true"` to `false`.
- Creates `/sdcard/Preferences.bak` before the first change, if that backup does not already exist. If the backup cannot be created, it aborts without changing the setting.
- Preserves the Preferences file's owner, group and permissions.
- Does not modify the Brave APK or Android system files.

## Remove

Uninstalling the module in KernelSU Manager does not revert the preference.

To restore the backup, force-stop Brave and copy the backup over the Preferences file. Then restore the file's original owner and permissions:

```
su
am force-stop com.brave.browser
cp /sdcard/Preferences.bak /data/data/com.brave.browser/app_chrome/Default/Preferences
dumpsys package com.brave.browser | grep -m1 userId
ls -ln /data/data/com.brave.browser/app_chrome/Default/Preferences
```

Use the UID/GID and permissions appropriate for your device; do not copy the example UID from another phone.

## Build

The GitHub Actions workflow creates a flashable ZIP when a `v*` tag is pushed. You can also run the workflow manually to download the ZIP as an Actions artifact.

KernelSU module documentation: [https://kernelsu.org/guide/module.html](https://kernelsu.org/guide/module.html)
