# English guide

[[Home|Home]] · [[German instructions|Anleitung]] · [[Troubleshooting in German|Problemloesung]]

Kopfhörer-Akku is a free, open-source Windows app by **Aldikiller**. It displays battery levels for up to two Bluetooth headphones in the system tray, a desktop widget, or both.

## Download and setup

1. Open the [latest release](https://github.com/Aldikiller/KopfhoererAkku/releases/latest) and download the installer or portable ZIP.
2. Install the app, or fully extract the ZIP into its own folder and run the app.
3. Turn on your headphones and connect them to Windows.
4. Select up to two devices in the app and click **Übernehmen** (Apply). If there are duplicate entries, choose the entry showing a battery level.

Requires Windows 10 build 19041 or later, or Windows 11, x64, with .NET Framework 4.8. Downloads are currently unsigned and Windows may display a warning. The installer selects startup with Windows by default; you can change this in the app’s right-click menu.

## Switch to English

Double-click a tray icon to open **Einstellungen**. Go to **Allgemein → Sprache / Language**, select **English**, then click **Speichern**. The interface changes immediately and remembers your choice. German is the default. English is available from version 1.2.0.

## New in 1.4.0

Single-click a system tray battery icon to open the overview of both headphones. Double-click opens settings. Each device has its own query timestamp. Previous readings are marked as not current when disconnected. The app retries after resume, unlock and Bluetooth connection changes. Windows may cache battery values: the timestamp indicates the last Windows query, not a confirmed new measurement by the headphones.

## Customize the display

Hover over a tray icon to see the device name, battery level and query age. Double-click opens settings; right-click opens the menu. If an icon is hidden, look in the Windows tray overflow under **^**.

Settings open in a simple view. Select **Advanced settings** for the detailed controls below. Switching views preserves unsaved changes.

Settings let you change device labels, colors, symbols, fonts, battery width, height, corner radius and outline thickness. Choose a battery with a number, or a number with a symbol. The live preview shows changes before you save. Windows controls the outer size of system-tray icons.

For the widget, open **Anzeige & Widget** before switching language, or the corresponding display/widget section in English. Select tray, widget or both. Scroll down for size, position, opacity, fonts, frame and layout options.

For a clear background, set background opacity and frame thickness to zero. Overall opacity also affects text and symbols. Drag the widget with the left mouse button to move it; double-click opens settings and right-click opens its menu.

![Desktop widget](https://raw.githubusercontent.com/Aldikiller/KopfhoererAkku/main/docs/Widget.png)

## Battery levels and warnings

The app can only display values supplied by Windows and the device driver. Some headphones do not expose a compatible battery level. Values may be rounded or delayed. Tested models are **JBL Live 770NC** and **JLab Rewind 2**; other models are not yet confirmed.

Your chosen color means connected; red means connected with at most 20% battery. Gray with × means disconnected. Yellow means the connection is uncertain and the displayed number may be cached. A question mark or dash means data is missing.

Low-battery warnings require a confirmed connection and a battery value. Use the notification test in general settings. Windows Do Not Disturb may suppress notifications.

If a device is missing, reconnect it in Windows, check both selected device entries and wait for the next polling interval. After standby, the app retries automatically for a short period. If values remain missing, reconnect the device and use **Refresh now**.

## Updates, privacy and removal

The optional GitHub update check is off by default. It opens the download page and never installs updates automatically. GitHub receives your IP address and app version during a check; device names and battery levels are not sent. No ads or telemetry. Settings stay on your computer.

Uninstall the installed version through Windows Settings → Apps. Settings remain in `%LOCALAPPDATA%\KopfhoererAkku`. For the portable version, disable startup with Windows, exit the app and delete its folder.

## Feedback and license

[Report an issue](https://github.com/Aldikiller/KopfhoererAkku/issues) with the headphone model, Windows and app versions, expected behavior and steps to reproduce. Please remove personal device IDs, Bluetooth addresses and private information from screenshots and logs. Reports of working models are welcome too.

[Source code](https://github.com/Aldikiller/KopfhoererAkku) · [Privacy](https://github.com/Aldikiller/KopfhoererAkku/blob/main/PRIVACY.md) · [MIT license](https://github.com/Aldikiller/KopfhoererAkku/blob/main/LICENSE)

Provided without warranty to the extent permitted by law.