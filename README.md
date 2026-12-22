# Samsung Galaxy Tab S6 Lite – LineageOS Installation & Troubleshooting Case Study

## Project Overview

For this project, I replaced the stock Samsung operating system on a **Samsung Galaxy Tab S6 Lite (SM-P610 / gta4xlwifi)** with **LineageOS 23.2**, an Android 16-based custom ROM.

The objective was to gain practical experience with Android device management, bootloader unlocking, ADB, custom recovery environments, firmware compatibility, operating system deployment, Google Apps installation, and troubleshooting.

## Device Information

- Device: Samsung Galaxy Tab S6 Lite
- Model: SM-P610
- Codename: gta4xlwifi
- Original OS: Android 13 / One UI 5.1.1
- Original firmware: P610XXS7FYD1
- Bootloader revision: 7
- Replacement OS: LineageOS 23.2
- Architecture: ARM64

## Tools and Technologies Used

- Android Debug Bridge (ADB)
- Samsung Download Mode
- LineageOS Recovery
- Samloader
- LineageOS installation packages
- MindTheGapps
- Windows Command Prompt / PowerShell
- USB debugging
- Android Developer Options

Some of the commands used during the project included:

```bash
adb devices
adb reboot download
adb shell getprop ro.boot.flash.locked
adb sideload <lineageos-file>.zip
```

## Installation Process

The first step was verifying that the tablet met the firmware requirements for the LineageOS build.

The device was already running Android 13 with Samsung firmware `P610XXS7FYD1`, which provided the required firmware base.

Developer Options were then enabled, followed by:

- OEM Unlocking
- USB Debugging

The tablet's bootloader was unlocked, which caused an expected factory reset.

After the reset, the initial Android setup process had to be completed again so Developer Options and USB Debugging could be re-enabled.

The tablet was then placed into Samsung Download Mode so that the LineageOS recovery environment could be installed.

After successfully installing LineageOS Recovery, the device was booted into recovery mode.

A factory reset and data format were performed from LineageOS Recovery before beginning the operating-system installation.

LineageOS was then transferred to the tablet using ADB sideload.

```bash
adb sideload lineage-23.2-<build>-gta4xlwifi-signed.zip
```

After installation completed successfully, the tablet booted into LineageOS.

## Google Apps Installation

After LineageOS was installed, I added Google services using **MindTheGapps for Android 16 / ARM64**.

The package used was:

```text
MindTheGapps-16.0.0-arm64-20261023_034858.zip
```

I renamed the package to:

```text
gapps.zip
```

and placed it inside the Android platform-tools directory.

From LineageOS Recovery, I selected:

**Apply Update → Apply from ADB**

Then I sideloaded the package from the computer:

```bash
adb sideload gapps.zip
```

During this process, I encountered two issues:

- Windows had renamed the package to `gapps.zip.zip`
- ADB temporarily reported the tablet as `unauthorized`

I corrected the filename, re-established ADB authorization, and verified the connection using:

```bash
adb devices
```

After the connection was restored, the Google Apps package sideloaded successfully.

The tablet was then rebooted and launched successfully with Google services available.

---

## Problems Encountered and Solutions

### Issue 1 – Bootloader Unlock Wiped the Device

#### Problem

Unlocking the Samsung bootloader triggered a complete factory reset.

Although this was expected behavior, the reset removed the previous Developer Options configuration, including USB debugging.

This temporarily prevented ADB from communicating with the tablet.

#### Solution

I completed the Android setup process again and returned to:

**Settings → About tablet → Software information**

I repeatedly selected the build number to reactivate Developer Options.

I then enabled USB debugging again.

ADB connectivity was verified using:

```bash
adb devices
```

#### What I Learned

Bootloader unlocking changes the security state of the device and usually wipes user data. Configuration settings such as USB debugging must therefore be restored before continuing with ADB-based work.

---

### Issue 2 – Recovery Flash Was Not Initially Detected

#### Problem

During the first attempt to install the LineageOS recovery image, the device was not detected correctly by the flashing process.

This prevented the recovery image from being transferred.

#### Solution

I verified that the tablet was correctly placed into Samsung Download Mode, checked the USB connection, and retried the flashing process.

On the next attempt, the transfer began successfully.

#### What I Learned

Device state is critical when working with bootloaders and firmware tools. A device may appear connected to Windows while still being unavailable to the flashing utility if it is not operating in the correct mode.

---

### Issue 3 – Samsung LOKE Flashing Failure

#### Problem

One of the most significant problems occurred while installing the recovery image.

Approximately **67.81 MiB** transferred successfully, but the process ended with:

```text
LOKE returned general failure (FAIL!)
```

The tablet also displayed:

```text
Only official released binaries are allowed to be flashed (RECOVERY)
```

This indicated that Samsung's bootloader security mechanism was preventing the custom recovery image from being installed.

#### Investigation

I checked the device's bootloader and OEM unlocking configuration.

Although the bootloader had previously been unlocked, the factory reset caused the OEM unlocking state to require verification again.

The OEM Unlocking option was initially missing.

After completing the Android setup process and checking Developer Options again, OEM Unlocking appeared as enabled and greyed out, indicating:

```text
Bootloader already unlocked
```

#### Solution

Once I confirmed that the bootloader remained unlocked, I rebooted the device back into Download Mode and repeated the recovery installation.

The second attempt completed successfully and reported:

```text
RECOVERY flash successful
```

I was then able to boot into LineageOS Recovery.

#### What I Learned

A bootloader can technically remain unlocked while the operating system's visible configuration creates confusion about its current security state.

Instead of assuming the unlock had failed, I verified the device state before attempting the flash again.

This prevented unnecessary recovery procedures and allowed me to isolate the actual problem.

---

### Issue 4 – Verifying the Bootloader State

#### Problem

After the failed recovery flash, I needed to determine whether the bootloader had actually relocked.

Guessing incorrectly could have resulted in repeating unnecessary steps or causing unnecessary recovery work.

#### Solution

ADB and Android system properties were used to verify the device state.

One command used was:

```bash
adb shell getprop ro.boot.flash.locked
```

A value of:

```text
0
```

indicated that the bootloader was unlocked.

#### What I Learned

System state should be verified using diagnostic information rather than assumptions.

This is similar to troubleshooting computers or networks: confirm the current state before attempting corrective action.

---

### Issue 5 – Installing LineageOS Through ADB Sideload

#### Problem

Once LineageOS Recovery was installed, the operating system still had to be transferred without relying on normal Android file storage.

#### Solution

From LineageOS Recovery, I performed:

**Factory Reset → Format Data / Factory Reset**

I then selected:

**Apply Update → Apply from ADB**

From the computer, I used:

```bash
adb sideload <lineageos-file>.zip
```

The installation package was transferred directly from the computer to the recovery environment and installed onto the tablet.

The installation completed successfully.

#### What I Learned

ADB sideload allows software packages to be transferred directly to a recovery environment even when the normal Android operating system is unavailable.

This is useful for operating-system installation, recovery, and device troubleshooting.

---

### Issue 6 – Google Apps File and ADB Authorization Problems

#### Problem

While installing Google Apps, the package initially failed to sideload correctly.

Windows had renamed the file to:

```text
gapps.zip.zip
```

ADB also temporarily displayed the device as:

```text
unauthorized
```

#### Solution

I corrected the filename to:

```text
gapps.zip
```

I then re-established the USB debugging authorization and checked the connection using:

```bash
adb devices
```

Once the device was detected correctly, I returned to LineageOS Recovery and successfully ran:

```bash
adb sideload gapps.zip
```

#### What I Learned

Small file-management issues and device authorization states can interrupt deployment even when the main operating-system installation is working correctly.

Verifying filenames, connection status, and ADB authorization helped isolate and resolve the problem quickly.

---

## Final Result

The Samsung Galaxy Tab S6 Lite successfully booted into **LineageOS 23.2 with Google services installed and functioning**.

The project resulted in a functional Android 16-based custom operating system replacing Samsung's original One UI environment.

More importantly, the project provided practical experience with:

- Android Debug Bridge
- Bootloader security
- Samsung Download Mode
- Custom recovery environments
- Operating-system installation
- Google Apps deployment
- Firmware compatibility
- Command-line troubleshooting
- Device authorization
- Device-state verification
- Failure recovery
- Root-cause analysis

## Key Takeaway

The most valuable part of this project was not simply installing LineageOS.

Several stages failed during the installation process, particularly while configuring the recovery environment and installing Google Apps. Rather than restarting the entire procedure, I used error messages, device-state information, ADB commands, file verification, and controlled retries to identify the cause of each failure.

This project strengthened my ability to approach technical problems systematically:

**Observe → Verify → Isolate → Correct → Test**

That troubleshooting process is directly applicable to IT support, system administration, cybersecurity, and other technical roles.
