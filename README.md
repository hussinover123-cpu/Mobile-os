# BIRDFAB OS MOBILE 1.0
Android launcher prototype for phones and tablets. It is an app that runs on Android, not a replacement operating system.

## Features
- Home screen with clock and date
- Searchable app drawer
- Light/dark appearance toggle
- Shortcuts to Android settings, Wi-Fi, display and home-app settings
- Android document picker for files
- About screen
- Home-screen role so Android can offer it as a default launcher

## Build with GitHub
Upload this folder's contents to the root of a GitHub repository. Open Actions and run **Build BIRDFAB OS Mobile APK**. Download artifact `BIRDFAB-OS-MOBILE-1.0-APK`, extract it and install `app-debug.apk`.

## Limits
The notification-access option only opens Android's settings; this prototype does not read notifications. Wi-Fi and display controls are delegated to Android. Some OEM devices may restrict launcher selection.
