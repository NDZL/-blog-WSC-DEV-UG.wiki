# Zebra Workstation Connect — Managed Configurations Mapping

Each row maps a managed configuration described at high level in `wsc-ag-en-2026.md` (§3) to its concrete `app_restrictions.xml` key, and gives a sample JSON snippet that exercises the feature (i.e. picks a real value, not *Do not change*).

- **Sources:** `app_restrictions.xml` (497 lines) + `strings.xml` (570 lines, supplies the actual `entryValues` per choice array).
- **Coverage:** every `<restriction>` key in the XML is matched.
- **JSON shape:** the standard Android Managed Configurations payload (the value an EMM persists in `RestrictionsManager`/`ApplicationPolicy.managedConfiguration`). Bundles become nested objects, `bundle_array` becomes an array of objects, choices are passed as their `entryValue` string.
- **Discontinued items** in the guide that no longer exist in the XML: *Monitor size (deprecated post-v5.1)*, *Notification Panel under Desktop UI Elements*, *Notification under Device-user Access*. These have no row.

A consolidated end-to-end JSON sample appears at the bottom (§3).

---

## 1. Top-level managed configurations

| # | Guide name (§3 of wsc-ag-en-2026.md) | XML `android:key` | XML type | Allowed `entryValues` | Sample JSON |
|---|---|---|---|---|---|
| 1 | Desktop orientation | `desktopOrientation` | choice | `do not change`, `0`=Landscape, `1`=Portrait (90° L), `2`=Landscape inverted (180°), `3`=Portrait inverted (270°) | `{ "desktopOrientation": "0" }` |
| 2 | Resolution and Size Mode | `resolutionAndSizeMode` | choice | `do not change`, `1`=Manual, `2`=Automatic | `{ "resolutionAndSizeMode": "2" }` |
| 3 | Desktop resolution | `desktopResolution` | choice | `do not change`, `1920,1080,200,10`, `1920,1200,200,11`, `800,600,320,0`, `1024,600,320,1`, `1024,768,320,2`, `1280,720,320,3`, `1280,800,320,4`, `1280,1024,240,5`, `1366,768,240,6`, `1440,900,240,7`, `1600,900,200,8`, `1680,1050,200,9`, `2560,1440,200,12` | `{ "desktopResolution": "1920,1080,200,10" }` |
| 4 | Screen size (inches) | `desktopCustomDensityScreenSize` | string | free-text decimal | `{ "desktopCustomDensityScreenSize": "23.8" }` |
| 5 | Freeform windows | `FreeformWindows` | choice | `do not change`, `1`=Turn On, `2`=Turn Off | `{ "FreeformWindows": "1" }` |
| 6 | Screen Capture | `captureScreenshot` | choice | `do not change`, `1`=Allow, `2`=Disallow | `{ "captureScreenshot": "2" }` |
| 7 | Persistence | `persistConfiguration` | choice (on/off) | `do not change`, `1`=Turn On, `2`=Turn Off | `{ "persistConfiguration": "1" }` |
| 8 | Configuration reset | `resetConfiguration` | choice (disable/enable) | `do not change`, `2`=Disable, `1`=Enable | `{ "resetConfiguration": "2" }` |
| 9 | Update behavior | `configurationMode` | choice | `do not change`, `OnNextDock`, `Immediately` | `{ "configurationMode": "Immediately" }` |
| 10 | App-launch Orientation | `appLaunchOrientationMode` | choice | `do not change`, `1`=Portrait, `2`=Landscape | `{ "appLaunchOrientationMode": "2" }` |
| 11 | Version | `zwcConfigurationVersion` | string | free-text | `{ "zwcConfigurationVersion": "2026-Q2-r1" }` |

## 2. Bundled managed configurations

### 2.1 Desktop UI Elements — bundle key `configDesktopUIElements`

| Guide sub-field (§3.1 row 6) | XML key | Allowed values (`statusIcon_values`) | Sample JSON |
|---|---|---|---|
| Shortcuts | `DesktopUIShortcuts` | `do not change`, `1`=Show, `2`=Hide | `{ "configDesktopUIElements": { "DesktopUIShortcuts": "2" } }` |
| Wallpaper | `DesktopUIWallpaper` | same | `{ "configDesktopUIElements": { "DesktopUIWallpaper": "2" } }` |
| Launcher Context Menu | `DesktopUIHomeContextMenu` | same | `{ "configDesktopUIElements": { "DesktopUIHomeContextMenu": "2" } }` |
| Taskbar | `DesktopUITaskBar` | same | `{ "configDesktopUIElements": { "DesktopUITaskBar": "2" } }` |
| Export managed configurations | `ExportConfigMenu` | same | `{ "configDesktopUIElements": { "ExportConfigMenu": "2" } }` |

> *Notification Panel* listed in the guide (row 6d) has no key in the current XML.

Combined sample (full kiosk hide):
```json
{
  "configDesktopUIElements": {
    "DesktopUIShortcuts": "2",
    "DesktopUIWallpaper": "2",
    "DesktopUIHomeContextMenu": "2",
    "DesktopUITaskBar": "2",
    "ExportConfigMenu": "2"
  }
}
```

### 2.2 Status icons — bundle key `configStatusIcons`

| Guide sub-field (§3.1 row 8) | XML key | Allowed values | Sample JSON snippet |
|---|---|---|---|
| Battery | `batteryStatusIcon` | `statusIcon_values` (`1`=Show, `2`=Hide) | `"batteryStatusIcon": "1"` |
| Bluetooth | `bluetoothStatusIcon` | same | `"bluetoothStatusIcon": "2"` |
| Cellular | `cellularStatusIcon` | same | `"cellularStatusIcon": "2"` |
| Ethernet | `ethernetStatusIcon` | same | `"ethernetStatusIcon": "1"` |
| VPN | `vpnStatusIcon` | same | `"vpnStatusIcon": "2"` |
| Wi-Fi | `wiFiStatusIcon` | same | `"wiFiStatusIcon": "1"` |
| SIP | `sipStatusIcon` | same | `"sipStatusIcon": "1"` |
| Settings UI from icons | `settingsFragmentsStatusIcons` | `statusIcon_settings_values` (`1`=Enable, `2`=Disable) | `"settingsFragmentsStatusIcons": "2"` |
| Audio settings from panel | `settingsFragmentAudioPanel` | same | `"settingsFragmentAudioPanel": "2"` |

Combined sample:
```json
{
  "configStatusIcons": {
    "batteryStatusIcon": "1",
    "bluetoothStatusIcon": "2",
    "cellularStatusIcon": "2",
    "ethernetStatusIcon": "1",
    "vpnStatusIcon": "2",
    "wiFiStatusIcon": "1",
    "sipStatusIcon": "1",
    "settingsFragmentsStatusIcons": "2",
    "settingsFragmentAudioPanel": "2"
  }
}
```

### 2.3 Desktop shortcuts — bundle key `configDesktopShortcuts`

| Guide sub-field (§3.1 row 9) | XML key | Allowed values | Sample JSON snippet |
|---|---|---|---|
| Shortcut sorting | `sortShortcuts` | `do not change`, `1`=Alphabetical, `2`=Time/date added | `"sortShortcuts": "1"` |
| Shortcut import file | `shortcutImportFile` | string (full device path) | `"shortcutImportFile": "/enterprise/usr/zwc/shortcuts.txt"` |
| User control over shortcuts | `shortcutUserControl` | `do not change`, `1`=Allow, `2`=Disallow | `"shortcutUserControl": "2"` |

Combined sample:
```json
{
  "configDesktopShortcuts": {
    "sortShortcuts": "1",
    "shortcutImportFile": "/enterprise/usr/zwc/shortcuts.txt",
    "shortcutUserControl": "2"
  }
}
```

### 2.4 Wallpaper — bundle key `configureWallpaper`

| Guide sub-field (§3.1 row 10) | XML key | Allowed values | Sample JSON snippet |
|---|---|---|---|
| Wallpaper image path | `wallpaperPath` | string (device path & filename) | `"wallpaperPath": "/enterprise/usr/zwc/wallpaper.png"` |
| User control of wallpaper | `userControl` | `do not change`, `1`=Allow, `2`=Disallow | `"userControl": "2"` |

Combined sample:
```json
{
  "configureWallpaper": {
    "wallpaperPath": "/enterprise/usr/zwc/wallpaper.png",
    "userControl": "2"
  }
}
```

### 2.5 Application behaviors — bundle key `configAppBehavior` → `appCriteria` (`bundle_array`) → `appBehavior`

This is a repeating group: one `appBehavior` entry per package the admin wants to control.

| Guide sub-field (§3.1 row 11 / §3.2) | XML key | Allowed values | Sample value |
|---|---|---|---|
| Package name | `autoMovePackagename` | string | `"com.symbol.emdk.emdkservice"` |
| Activity name (optional) | `appBehaviorActivityname` | string | `""` (blank → main activity) |
| On Docking → Action | `dockingCondition.dockingAction` | `1`=Stop, `2`=Launch, `3`=Move | `"2"` |
| On Docking → Window state | `dockingCondition.dockingWindowState` | `1`=Minimize, `2`=Maximize, `3`=Restore | `"2"` |
| On Undocking → Action | `undockingCondition.undockingAction` | `1`=Stop, `2`=Launch, `3`=Move (no Window state on undock) | `"3"` |
| Device-user Access → All Apps | `accessibilityOptions.accessibilityAllApps` | `1`=Allow, `2`=Disallow | `"1"` |
| Device-user Access → Create Shortcut | `accessibilityOptions.accessibilityCreateShortcut` | same | `"1"` |
| Device-user Access → Launch Shortcut | `accessibilityOptions.accessibilityLaunchShortcut` | same | `"1"` |
| Device-user Access → Taskbar Move to Desktop | `accessibilityOptions.accessibilityTaskbarMoveToDesktop` | same | `"1"` |
| Device-user Access → Taskbar Move to Device | `accessibilityOptions.accessibilityTaskbarMoveToDevice` | same | `"1"` |
| Device-user Access → Taskbar Icon | `accessibilityOptions.taskbarIcon` | `1`=Show, `2`=Hide | `"1"` |
| Immersive-mode Taskbar (auto-hide) | `taskbarImmersiveMode` | `1`=Show, `2`=Hide | `"2"` |

> The guide also lists a *Notification* sub-option under Device-user Access (§3.2). It is not present as a key in the current XML.

Combined sample (one entry that launches Enterprise Browser maximized on dock and moves it back to the device on undock, with full user access):
```json
{
  "configAppBehavior": {
    "appCriteria": [
      {
        "appBehavior": {
          "autoMovePackagename": "com.symbol.enterprisebrowser",
          "appBehaviorActivityname": "",
          "dockingCondition": {
            "dockingAction": "2",
            "dockingWindowState": "2"
          },
          "undockingCondition": {
            "undockingAction": "3"
          },
          "accessibilityOptions": {
            "accessibilityAllApps": "1",
            "accessibilityCreateShortcut": "1",
            "accessibilityLaunchShortcut": "1",
            "accessibilityTaskbarMoveToDesktop": "1",
            "accessibilityTaskbarMoveToDevice": "1",
            "taskbarIcon": "1"
          },
          "taskbarImmersiveMode": "2"
        }
      }
    ]
  }
}
```

### 2.6 Default SIP — bundle key `DefaultSIP`

| Guide sub-field (§3.1 row 13) | XML key | Type | Sample JSON snippet |
|---|---|---|---|
| Package name | `sipPackagename` | string | `"sipPackagename": "com.google.android.inputmethod.latin"` |
| Class name *(guide says "Class name", XML key is `sipActivityname`)* | `sipActivityname` | string | `"sipActivityname": "com.android.inputmethod.latin.LatinIME"` |

Combined sample:
```json
{
  "DefaultSIP": {
    "sipPackagename": "com.google.android.inputmethod.latin",
    "sipActivityname": "com.android.inputmethod.latin.LatinIME"
  }
}
```

### 2.7 Taskbar — bundle key `TaskbarCapability`

| Guide sub-field (§3.1 row 14) | XML key | Allowed values | Sample JSON snippet |
|---|---|---|---|
| All Apps Button | `AllAppsButton` | `statusIcon_settings_values` (`1`=Enable, `2`=Disable) | `"AllAppsButton": "2"` |
| Mobile App Icons | `DisplayMobileApps` | `statusIcon_values` (`1`=Show, `2`=Hide) | `"DisplayMobileApps": "2"` |

Combined sample:
```json
{
  "TaskbarCapability": {
    "AllAppsButton": "2",
    "DisplayMobileApps": "2"
  }
}
```

### 2.8 Device behaviors — bundle key `DeviceCapability`

| Guide sub-field (§3.1 row 15) | XML key | Allowed values | Sample JSON snippet |
|---|---|---|---|
| Screen dimming | `DimmingMobileScreen` | `do not change`, `1`=Turn On, `2`=Turn Off | `"DimmingMobileScreen": "1"` |

Combined sample:
```json
{
  "DeviceCapability": {
    "DimmingMobileScreen": "1"
  }
}
```

---

## 3. End-to-end exercise of every key

A single JSON payload that sets a meaningful (non-*Do not change*) value for every restriction in `app_restrictions.xml`:

```json
{
  "desktopOrientation": "0",
  "resolutionAndSizeMode": "1",
  "desktopResolution": "1920,1080,200,10",
  "desktopCustomDensityScreenSize": "23.8",

  "configDesktopUIElements": {
    "DesktopUIShortcuts": "1",
    "DesktopUIWallpaper": "1",
    "DesktopUIHomeContextMenu": "2",
    "DesktopUITaskBar": "1",
    "ExportConfigMenu": "2"
  },

  "FreeformWindows": "2",

  "configStatusIcons": {
    "batteryStatusIcon": "1",
    "bluetoothStatusIcon": "1",
    "cellularStatusIcon": "1",
    "ethernetStatusIcon": "1",
    "vpnStatusIcon": "2",
    "wiFiStatusIcon": "1",
    "sipStatusIcon": "1",
    "settingsFragmentsStatusIcons": "2",
    "settingsFragmentAudioPanel": "2"
  },

  "configDesktopShortcuts": {
    "shortcutUserControl": "2",
    "sortShortcuts": "1",
    "shortcutImportFile": "/enterprise/usr/zwc/shortcuts.txt"
  },

  "configureWallpaper": {
    "wallpaperPath": "/enterprise/usr/zwc/wallpaper.png",
    "userControl": "2"
  },

  "configAppBehavior": {
    "appCriteria": [
      {
        "appBehavior": {
          "autoMovePackagename": "com.symbol.enterprisebrowser",
          "appBehaviorActivityname": "",
          "dockingCondition": {
            "dockingAction": "2",
            "dockingWindowState": "2"
          },
          "undockingCondition": {
            "undockingAction": "3"
          },
          "accessibilityOptions": {
            "accessibilityAllApps": "1",
            "accessibilityCreateShortcut": "1",
            "accessibilityLaunchShortcut": "1",
            "accessibilityTaskbarMoveToDesktop": "1",
            "accessibilityTaskbarMoveToDevice": "1",
            "taskbarIcon": "1"
          },
          "taskbarImmersiveMode": "2"
        }
      },
      {
        "appBehavior": {
          "autoMovePackagename": "com.android.chrome",
          "appBehaviorActivityname": "",
          "dockingCondition": {
            "dockingAction": "3",
            "dockingWindowState": "2"
          },
          "undockingCondition": {
            "undockingAction": "1"
          },
          "accessibilityOptions": {
            "accessibilityAllApps": "1",
            "accessibilityCreateShortcut": "2",
            "accessibilityLaunchShortcut": "1",
            "accessibilityTaskbarMoveToDesktop": "1",
            "accessibilityTaskbarMoveToDevice": "2",
            "taskbarIcon": "1"
          },
          "taskbarImmersiveMode": "1"
        }
      }
    ]
  },

  "captureScreenshot": "2",

  "DefaultSIP": {
    "sipPackagename": "com.google.android.inputmethod.latin",
    "sipActivityname": "com.android.inputmethod.latin.LatinIME"
  },

  "TaskbarCapability": {
    "AllAppsButton": "1",
    "DisplayMobileApps": "1"
  },

  "DeviceCapability": {
    "DimmingMobileScreen": "1"
  },

  "persistConfiguration": "1",
  "resetConfiguration": "2",
  "configurationMode": "Immediately",
  "appLaunchOrientationMode": "2",
  "zwcConfigurationVersion": "2026-Q2-r1"
}
```

---

## 4. Drift between guide and current XML

| Discontinued / mismatch | Notes |
|---|---|
| `monitor_size` (Monitor size, deprecated post-v5.1) | No XML key — guide §3.1 row 4 marked deprecated; replace with `desktopCustomDensityScreenSize`. |
| Notification Panel toggle under *Desktop UI Elements* | Documented in guide §3.1 row 6d but no XML key in current `configDesktopUIElements` bundle. |
| *Notification* under *Device-user Access* | Documented in guide §3.2 but no XML key in current `accessibilityOptions` bundle. |
| Field naming: guide says **Class name** for the SIP, XML uses **`sipActivityname`** | Same field, different label. |
| Field naming: guide says **Package name** for app behaviors, XML uses **`autoMovePackagename`** | Same field. |
| `dockingWindowState` exists but **no `undockingWindowState`** | Matches the guide: *Window state* applies only to the docking action. |
| `shortcutUserControl` (Allow/Disallow user control of shortcuts) | Implied by guide but not called out in §3.1 row 9. |
| Resolutions in XML | XML offers more values than the guide (1280×800, 1280×1024, 1366×768, 1440×900, 1600×900, 1680×1050, 2560×1440) in addition to the six listed in the screenshot. |
