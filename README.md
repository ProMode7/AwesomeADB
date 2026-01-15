# Awesome ADB

![Awesome ADB Banner](./feature.png)

A comprehensive collection of ADB (Android Debug Bridge) commands, tips, and tricks. This guide covers everything from basic usage to advanced debugging and new features in recent Android versions (Android 14/15).

## Table of Contents
- [Basic Usage](#basic-usage)
- [Device Connection Management](#device-connection-management)
- [App Management](#app-management)
- [File Management](#file-management)
- [Input & Interaction](#input--interaction)
- [Log & Debugging](#log--debugging)
- [Device Information](#device-information)
- [System Modification](#system-modification)
- [New in Android 14 & 15](#new-in-android-14--15)
- [Troubleshooting](#troubleshooting)

## Basic Usage

### Command Syntax
```sh
adb [-d|-e|-s <serialNumber>] <command>
```
- `-d`: Target the only connected USB device.
- `-e`: Target the only running emulator.
- `-s <serialNumber>`: Target a specific device by serial number.

### Server Management
- **Start Server**: `adb start-server`
- **Kill Server**: `adb kill-server`
- **Restart Server on specific port**: `adb -P <port> start-server` (Default: 5037)

### Run as Root
- **Restart adbd as root**: `adb root` (Requires a debuggable build or a rooted device)
- **Restart adbd as user**: `adb unroot`

### Version
- **Check ADB version**: `adb version`

## Device Connection Management

### List Devices
```sh
adb devices -l
```
Prints a list of connected devices with details.

### Wireless Debugging

#### Prerequisites
- **Android Device**: Android 11+ for native wireless debugging (recommended), or Android 10- with USB cable for initial setup.
- **Network**: Workstation and device MUST be on the **same Wi-Fi network**.
- **SDK Platform Tools**: Ensure you have the latest version (30.0.0+).

#### Android 11+ (Native Wireless Debugging)
_No USB cable needed for setup._

1. **Enable Developer Options**: Settings > About phone > Tap `Build number` 7 times.
2. **Enable Wireless Debugging**: Settings > System > Developer options > Toggle `Wireless debugging`.
3. **Pairing (First time only)**:
   - Tap `Wireless debugging` text (not the toggle) to enter the menu.
   - Tap `Pair device with pairing code`.
   - Note the **IP Address**, **Port**, and **Pairing Code** (e.g., `192.168.1.100:34587` and `123456`).
   - On PC run:
     ```sh
     adb pair <ip>:<port>
     # Enter the 6-digit pairing code when prompted
     ```
4. **Connecting**:
   - Once paired, the device displays "Successfully paired".
   - Back on the main `Wireless debugging` screen, note the **IP Address & Port** (This port is different from the pairing port!).
   - On PC run:
     ```sh
     adb connect <ip>:<port>
     ```
   - Verify connection with `adb devices`.

#### Android 10 and below (TCP/IP Mode)
_Requires USB cable for initial setup._

1. Connect device via USB.
2. Ensure device is on same Wi-Fi.
3. Switch ADB to TCP/IP mode:
   ```sh
   adb tcpip 5555
   ```
4. Disconnect USB cable.
5. Find device IP address (Settings > About phone > Status OR `adb shell ip addr show wlan0`).
6. Connect via IP:
   ```sh
   adb connect <device_ip>:5555
   ```
7. To revert to USB mode later:
   ```sh
   adb usb
   ```

#### Troubleshooting Wireless Debugging
- **"Connection Refused"**: The port often changes when you toggle Wi-Fi or restart the device in Android 11+. Check the screen again for the proper port.
- **Wrong Password/Code**: Pairing codes change every time you open the "Pair with code" dialog.
- **Firewall**: Ensure your computer's firewall allows incoming/outgoing connections for `adb`.
- **AP Isolation**: Some corporate/public Wi-Fi networks block devices from seeing each other (Client Isolation). Use a private home network or hotspot.
- **Randomized MAC**: If connection drops, try disabling "Randomized MAC address" in your phone's Wi-Fi settings for that network.
- **"Target machine actively refused"**: Often happens if you try to connect to the wrong port or if `Wireless Debugging` turned itself off (it often turns off automatically on sleep/disconnect).

## App Management

### Installation
- **Install APK**: `adb install <path_to_apk>`
- **Install (Reinstall/Keep Data)**: `adb install -r <path_to_apk>`
- **Install (Grant all runtime permissions)**: `adb install -g <path_to_apk>`
- **Install Multiple APKs (Split APKs)**: `adb install-multiple <apk1> <apk2> ...`

### Uninstallation
- **Uninstall App**: `adb uninstall <package_name>`
- **Uninstall (Keep Data)**: `adb uninstall -k <package_name>`

### Package Management
- **List all packages**: `adb shell pm list packages`
- **List 3rd party packages**: `adb shell pm list packages -3`
- **List system packages**: `adb shell pm list packages -s`
- **Search package**: `adb shell pm list packages | grep "keyword"`
- **Clear App Data**: `adb shell pm clear <package_name>`
- **Path to APK**: `adb shell pm path <package_name>`

### Activity & Service
- **Start Activity**:
  ```sh
  adb shell am start -n <package_name>/<activity_name>
  ```
- **Force Stop App**: `adb shell am force-stop <package_name>`
- **Start Service**: `adb shell am startservice -n <package_name>/<service_name>`
- **Stop Service**: `adb shell am stopservice -n <package_name>/<service_name>`

## File Management

### Copying Files
- **PC to Device (Push)**:
  ```sh
  adb push <local_path> <remote_path>
  ```
- **Device to PC (Pull)**:
  ```sh
  adb pull <remote_path> <local_path>
  ```

## Input & Interaction

### Text Input
- **Input text**: `adb shell input text "hello world"` (Spaces usually need escaping like `%s` or quoting)

### Key Events
- **Press Home**: `adb shell input keyevent 3`
- **Press Back**: `adb shell input keyevent 4`
- **Press Menu**: `adb shell input keyevent 82`
- **Press Power**: `adb shell input keyevent 26`
- **Wake Up**: `adb shell input keyevent 224` or `SPACE`

### Touch & Swipe
- **Tap**: `adb shell input tap <x> <y>`
- **Swipe**: `adb shell input swipe <x1> <y1> <x2> <y2> [duration_ms]`

## Log & Debugging

### Logcat
- **View Log**: `adb logcat`
- **Filter by tag**: `adb logcat -s <TAG_NAME>`
- **Filter by level**: `adb logcat *:E` (Shows Errors and above)
  - V: Verbose
  - D: Debug
  - I: Info
  - W: Warning
  - E: Error
  - F: Fatal
- **Clear buffer**: `adb logcat -c`
- **Write to file**: `adb logcat -d > log.txt`

### Dumpsys
- **View System Service Status**: `adb shell dumpsys`
- **Battery Info**: `adb shell dumpsys battery`
  - Mock battery level: `adb shell dumpsys battery set level 100`
  - Reset mock: `adb shell dumpsys battery reset`
- **Window Info**: `adb shell dumpsys window`
- **Activity Info**: `adb shell dumpsys activity`

## Device Information

- **Model Name**: `adb shell getprop ro.product.model`
- **Android Version**: `adb shell getprop ro.build.version.release`
- **SDK Version**: `adb shell getprop ro.build.version.sdk`
- **Serial Number**: `adb get-serialno`
- **Screen Resolution**: `adb shell wm size`
- **Screen Density**: `adb shell wm density`
- **IP Address**: `adb shell ip addr show wlan0`

## System Modification

### Screencast & Screenshot
- **Take Screenshot**: `adb shell screencap -p /sdcard/sc.png`
- **Record Screen**: `adb shell screenrecord /sdcard/video.mp4`
  - Limit time: `--time-limit <seconds>`
  - Size: `--size <widthxheight>`

### Permissions (AppOps)
- **Grant Permission**: `adb shell pm grant <package_name> <permission>`
- **Revoke Permission**: `adb shell pm revoke <package_name> <permission>`

## New in Android 14 & 15

### Android 14
- **Bypass Low Target SDK Block**:
  Android 14 blocks installation of apps targeting very old API levels. Bypass this with:
  ```sh
  adb install --bypass-low-target-sdk-block <filename.apk>
  ```
- **Permission Management**: Enhanced control via `adb shell appops set` and `adb shell pm grant/revoke` for granular permission testing.

### Android 15 (Scheduled/Preview Features)
- **Screen Recording**: Enhanced partial screen sharing capabilities available to apps.
- **Satellite Connectivity**: Debugging satellite connection states via `ServiceState`.
- **App Archiving**: OS-level support for archiving can be triggered/tested via shell commands (details evolving).

## Troubleshooting

### "List of devices attached" is empty
- Check USB cable.
- Enable USB Debugging in Developer Options.
- Check installed drivers.

### "Unauthorized" status
- Put device in PTP/MTP mode.
- Revoke USB debugging authorizations in Developer Options and reconnect.
- Check the "Always allow from this computer" prompt on the device.

### "adb server version (x) doesn't match this client (y)"
- You have multiple ADB versions installed (e.g., from Android Studio and a standalone package).
- Kill the server and ensure `adb` in your PATH is the one you expect.
