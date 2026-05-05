# Zebra Workstation Connect — Managed Configurations Mapping

Each row maps a managed configuration described at high level in `wsc-ag-en-2026.md` (§3) to its concrete `app_restrictions.xml` key, and gives a sample JSON snippet that exercises the feature (i.e. picks a real value, not *Do not change*).

- **Sources:** `app_restrictions.xml` (497 lines) + `strings.xml` (570 lines, supplies the actual `entryValues` per choice array).
- **Coverage:** every `<restriction>` key in the XML is matched.
- **JSON shape:** Google `androidenterprise#managedConfiguration` schema (same shape as the files in `assets/`). The payload is a `managedProperty` array; each entry is `{ "key": "<xmlKey>", "valueString": "<value>" }` for scalar restrictions, `{ "key": "<xmlKey>", "valueBundle": { "managedProperty": [ … ] } }` for bundles, and `{ "key": "<xmlKey>", "valueBundleArray": [ { "managedProperty": [ … ] }, … ] }` for repeating groups. Choices are passed as their `entryValue` string.
- **Discontinued items** in the guide that no longer exist in the XML: *Monitor size (deprecated post-v5.1)*, *Notification Panel under Desktop UI Elements*, *Notification under Device-user Access*. These have no row.

A consolidated end-to-end JSON sample appears at the bottom (§3).

---

## 1. Top-level managed configurations

| # | Guide name (§3 of wsc-ag-en-2026.md) | XML `android:key` | XML type | Allowed `entryValues` | Sample managedProperty |
|---|---|---|---|---|---|
| 1 | Desktop orientation | `desktopOrientation` | choice | `do not change`, `0`=Landscape, `1`=Portrait (90° L), `2`=Landscape inverted (180°), `3`=Portrait inverted (270°) | `{ "key": "desktopOrientation", "valueString": "0" }` |
| 2 | Resolution and Size Mode | `resolutionAndSizeMode` | choice | `do not change`, `1`=Manual, `2`=Automatic | `{ "key": "resolutionAndSizeMode", "valueString": "2" }` |
| 3 | Desktop resolution | `desktopResolution` | choice | `do not change`, `1920,1080,200,10`, `1920,1200,200,11`, `800,600,320,0`, `1024,600,320,1`, `1024,768,320,2`, `1280,720,320,3`, `1280,800,320,4`, `1280,1024,240,5`, `1366,768,240,6`, `1440,900,240,7`, `1600,900,200,8`, `1680,1050,200,9`, `2560,1440,200,12` | `{ "key": "desktopResolution", "valueString": "1920,1080,200,10" }` |
| 4 | Screen size (inches) | `desktopCustomDensityScreenSize` | string | free-text decimal | `{ "key": "desktopCustomDensityScreenSize", "valueString": "23.8" }` |
| 5 | Freeform windows | `FreeformWindows` | choice | `do not change`, `1`=Turn On, `2`=Turn Off | `{ "key": "FreeformWindows", "valueString": "1" }` |
| 6 | Screen Capture | `captureScreenshot` | choice | `do not change`, `1`=Allow, `2`=Disallow | `{ "key": "captureScreenshot", "valueString": "2" }` |
| 7 | Persistence | `persistConfiguration` | choice (on/off) | `do not change`, `1`=Turn On, `2`=Turn Off | `{ "key": "persistConfiguration", "valueString": "1" }` |
| 8 | Configuration reset | `resetConfiguration` | choice (disable/enable) | `do not change`, `2`=Disable, `1`=Enable | `{ "key": "resetConfiguration", "valueString": "2" }` |
| 9 | Update behavior | `configurationMode` | choice | `do not change`, `OnNextDock`, `Immediately` | `{ "key": "configurationMode", "valueString": "Immediately" }` |
| 10 | App-launch Orientation | `appLaunchOrientationMode` | choice | `do not change`, `1`=Portrait, `2`=Landscape | `{ "key": "appLaunchOrientationMode", "valueString": "2" }` |
| 11 | Version | `zwcConfigurationVersion` | string | free-text | `{ "key": "zwcConfigurationVersion", "valueString": "2026-Q2-r1" }` |

## 2. Bundled managed configurations

### 2.1 Desktop UI Elements — bundle key `configDesktopUIElements`

| Guide sub-field (§3.1 row 6) | XML key | Allowed values (`statusIcon_values`) | Sample managedProperty |
|---|---|---|---|
| Shortcuts | `DesktopUIShortcuts` | `do not change`, `1`=Show, `2`=Hide | `{ "key": "DesktopUIShortcuts", "valueString": "2" }` |
| Wallpaper | `DesktopUIWallpaper` | same | `{ "key": "DesktopUIWallpaper", "valueString": "2" }` |
| Launcher Context Menu | `DesktopUIHomeContextMenu` | same | `{ "key": "DesktopUIHomeContextMenu", "valueString": "2" }` |
| Taskbar | `DesktopUITaskBar` | same | `{ "key": "DesktopUITaskBar", "valueString": "2" }` |
| Export managed configurations | `ExportConfigMenu` | same | `{ "key": "ExportConfigMenu", "valueString": "2" }` |

> *Notification Panel* listed in the guide (row 6d) has no key in the current XML.

Combined sample (full kiosk hide):
```json
{
    "kind": "androidenterprise#managedConfiguration",
    "productId": "com.zebra.workstationconnect.release",
    "managedProperty": [{
        "key": "configDesktopUIElements",
        "valueBundle": {
            "managedProperty": [{
                "key": "DesktopUIShortcuts",
                "valueString": "2"
            }, {
                "key": "DesktopUIWallpaper",
                "valueString": "2"
            }, {
                "key": "DesktopUIHomeContextMenu",
                "valueString": "2"
            }, {
                "key": "DesktopUITaskBar",
                "valueString": "2"
            }, {
                "key": "ExportConfigMenu",
                "valueString": "2"
            }]
        }
    }]
}
```

### 2.2 Status icons — bundle key `configStatusIcons`

| Guide sub-field (§3.1 row 8) | XML key | Allowed values | Sample managedProperty |
|---|---|---|---|
| Battery | `batteryStatusIcon` | `statusIcon_values` (`1`=Show, `2`=Hide) | `{ "key": "batteryStatusIcon", "valueString": "1" }` |
| Bluetooth | `bluetoothStatusIcon` | same | `{ "key": "bluetoothStatusIcon", "valueString": "2" }` |
| Cellular | `cellularStatusIcon` | same | `{ "key": "cellularStatusIcon", "valueString": "2" }` |
| Ethernet | `ethernetStatusIcon` | same | `{ "key": "ethernetStatusIcon", "valueString": "1" }` |
| VPN | `vpnStatusIcon` | same | `{ "key": "vpnStatusIcon", "valueString": "2" }` |
| Wi-Fi | `wiFiStatusIcon` | same | `{ "key": "wiFiStatusIcon", "valueString": "1" }` |
| SIP | `sipStatusIcon` | same | `{ "key": "sipStatusIcon", "valueString": "1" }` |
| Settings UI from icons | `settingsFragmentsStatusIcons` | `statusIcon_settings_values` (`1`=Enable, `2`=Disable) | `{ "key": "settingsFragmentsStatusIcons", "valueString": "2" }` |
| Audio settings from panel | `settingsFragmentAudioPanel` | same | `{ "key": "settingsFragmentAudioPanel", "valueString": "2" }` |

Combined sample:
```json
{
    "kind": "androidenterprise#managedConfiguration",
    "productId": "com.zebra.workstationconnect.release",
    "managedProperty": [{
        "key": "configStatusIcons",
        "valueBundle": {
            "managedProperty": [{
                "key": "batteryStatusIcon",
                "valueString": "1"
            }, {
                "key": "bluetoothStatusIcon",
                "valueString": "2"
            }, {
                "key": "cellularStatusIcon",
                "valueString": "2"
            }, {
                "key": "ethernetStatusIcon",
                "valueString": "1"
            }, {
                "key": "vpnStatusIcon",
                "valueString": "2"
            }, {
                "key": "wiFiStatusIcon",
                "valueString": "1"
            }, {
                "key": "sipStatusIcon",
                "valueString": "1"
            }, {
                "key": "settingsFragmentsStatusIcons",
                "valueString": "2"
            }, {
                "key": "settingsFragmentAudioPanel",
                "valueString": "2"
            }]
        }
    }]
}
```

### 2.3 Desktop shortcuts — bundle key `configDesktopShortcuts`

| Guide sub-field (§3.1 row 9) | XML key | Allowed values | Sample managedProperty |
|---|---|---|---|
| Shortcut sorting | `sortShortcuts` | `do not change`, `1`=Alphabetical, `2`=Time/date added | `{ "key": "sortShortcuts", "valueString": "1" }` |
| Shortcut import file | `shortcutImportFile` | string (full device path) | `{ "key": "shortcutImportFile", "valueString": "/enterprise/usr/zwc/shortcuts.txt" }` |
| User control over shortcuts | `shortcutUserControl` | `do not change`, `1`=Allow, `2`=Disallow | `{ "key": "shortcutUserControl", "valueString": "2" }` |

Combined sample:
```json
{
    "kind": "androidenterprise#managedConfiguration",
    "productId": "com.zebra.workstationconnect.release",
    "managedProperty": [{
        "key": "configDesktopShortcuts",
        "valueBundle": {
            "managedProperty": [{
                "key": "sortShortcuts",
                "valueString": "1"
            }, {
                "key": "shortcutImportFile",
                "valueString": "/enterprise/usr/zwc/shortcuts.txt"
            }, {
                "key": "shortcutUserControl",
                "valueString": "2"
            }]
        }
    }]
}
```

### 2.4 Wallpaper — bundle key `configureWallpaper`

| Guide sub-field (§3.1 row 10) | XML key | Allowed values | Sample managedProperty |
|---|---|---|---|
| Wallpaper image path | `wallpaperPath` | string (device path & filename) | `{ "key": "wallpaperPath", "valueString": "/enterprise/usr/zwc/wallpaper.png" }` |
| User control of wallpaper | `userControl` | `do not change`, `1`=Allow, `2`=Disallow | `{ "key": "userControl", "valueString": "2" }` |

Combined sample:
```json
{
    "kind": "androidenterprise#managedConfiguration",
    "productId": "com.zebra.workstationconnect.release",
    "managedProperty": [{
        "key": "configureWallpaper",
        "valueBundle": {
            "managedProperty": [{
                "key": "wallpaperPath",
                "valueString": "/enterprise/usr/zwc/wallpaper.png"
            }, {
                "key": "userControl",
                "valueString": "2"
            }]
        }
    }]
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
    "kind": "androidenterprise#managedConfiguration",
    "productId": "com.zebra.workstationconnect.release",
    "managedProperty": [{
        "key": "configAppBehavior",
        "valueBundle": {
            "managedProperty": [{
                "key": "appCriteria",
                "valueBundleArray": [{
                    "managedProperty": [{
                        "key": "autoMovePackagename",
                        "valueString": "com.symbol.enterprisebrowser"
                    }, {
                        "key": "appBehaviorActivityname",
                        "valueString": ""
                    }, {
                        "key": "dockingCondition",
                        "valueBundle": {
                            "managedProperty": [{
                                "key": "dockingAction",
                                "valueString": "2"
                            }, {
                                "key": "dockingWindowState",
                                "valueString": "2"
                            }]
                        }
                    }, {
                        "key": "undockingCondition",
                        "valueBundle": {
                            "managedProperty": [{
                                "key": "undockingAction",
                                "valueString": "3"
                            }]
                        }
                    }, {
                        "key": "accessibilityOptions",
                        "valueBundle": {
                            "managedProperty": [{
                                "key": "accessibilityAllApps",
                                "valueString": "1"
                            }, {
                                "key": "accessibilityCreateShortcut",
                                "valueString": "1"
                            }, {
                                "key": "accessibilityLaunchShortcut",
                                "valueString": "1"
                            }, {
                                "key": "accessibilityTaskbarMoveToDesktop",
                                "valueString": "1"
                            }, {
                                "key": "accessibilityTaskbarMoveToDevice",
                                "valueString": "1"
                            }, {
                                "key": "taskbarIcon",
                                "valueString": "1"
                            }]
                        }
                    }, {
                        "key": "taskbarImmersiveMode",
                        "valueString": "2"
                    }]
                }]
            }]
        }
    }]
}
```

### 2.6 Default SIP — bundle key `DefaultSIP`

| Guide sub-field (§3.1 row 13) | XML key | Type | Sample managedProperty |
|---|---|---|---|
| Package name | `sipPackagename` | string | `{ "key": "sipPackagename", "valueString": "com.google.android.inputmethod.latin" }` |
| Class name *(guide says "Class name", XML key is `sipActivityname`)* | `sipActivityname` | string | `{ "key": "sipActivityname", "valueString": "com.android.inputmethod.latin.LatinIME" }` |

Combined sample:
```json
{
    "kind": "androidenterprise#managedConfiguration",
    "productId": "com.zebra.workstationconnect.release",
    "managedProperty": [{
        "key": "DefaultSIP",
        "valueBundle": {
            "managedProperty": [{
                "key": "sipPackagename",
                "valueString": "com.google.android.inputmethod.latin"
            }, {
                "key": "sipActivityname",
                "valueString": "com.android.inputmethod.latin.LatinIME"
            }]
        }
    }]
}
```

### 2.7 Taskbar — bundle key `TaskbarCapability`

| Guide sub-field (§3.1 row 14) | XML key | Allowed values | Sample managedProperty |
|---|---|---|---|
| All Apps Button | `AllAppsButton` | `statusIcon_settings_values` (`1`=Enable, `2`=Disable) | `{ "key": "AllAppsButton", "valueString": "2" }` |
| Mobile App Icons | `DisplayMobileApps` | `statusIcon_values` (`1`=Show, `2`=Hide) | `{ "key": "DisplayMobileApps", "valueString": "2" }` |

Combined sample:
```json
{
    "kind": "androidenterprise#managedConfiguration",
    "productId": "com.zebra.workstationconnect.release",
    "managedProperty": [{
        "key": "TaskbarCapability",
        "valueBundle": {
            "managedProperty": [{
                "key": "AllAppsButton",
                "valueString": "2"
            }, {
                "key": "DisplayMobileApps",
                "valueString": "2"
            }]
        }
    }]
}
```

### 2.8 Device behaviors — bundle key `DeviceCapability`

| Guide sub-field (§3.1 row 15) | XML key | Allowed values | Sample managedProperty |
|---|---|---|---|
| Screen dimming | `DimmingMobileScreen` | `do not change`, `1`=Turn On, `2`=Turn Off | `{ "key": "DimmingMobileScreen", "valueString": "1" }` |

Combined sample:
```json
{
    "kind": "androidenterprise#managedConfiguration",
    "productId": "com.zebra.workstationconnect.release",
    "managedProperty": [{
        "key": "DeviceCapability",
        "valueBundle": {
            "managedProperty": [{
                "key": "DimmingMobileScreen",
                "valueString": "1"
            }]
        }
    }]
}
```

---

## 3. End-to-end exercise of every key

A single JSON payload that sets a meaningful (non-*Do not change*) value for every restriction in `app_restrictions.xml`:

```json
{
    "kind": "androidenterprise#managedConfiguration",
    "productId": "com.zebra.workstationconnect.release",
    "managedProperty": [{
        "key": "desktopOrientation",
        "valueString": "0"
    }, {
        "key": "resolutionAndSizeMode",
        "valueString": "1"
    }, {
        "key": "desktopResolution",
        "valueString": "1920,1080,200,10"
    }, {
        "key": "desktopCustomDensityScreenSize",
        "valueString": "23.8"
    }, {
        "key": "configDesktopUIElements",
        "valueBundle": {
            "managedProperty": [{
                "key": "DesktopUIShortcuts",
                "valueString": "1"
            }, {
                "key": "DesktopUIWallpaper",
                "valueString": "1"
            }, {
                "key": "DesktopUIHomeContextMenu",
                "valueString": "2"
            }, {
                "key": "DesktopUITaskBar",
                "valueString": "1"
            }, {
                "key": "ExportConfigMenu",
                "valueString": "2"
            }]
        }
    }, {
        "key": "FreeformWindows",
        "valueString": "2"
    }, {
        "key": "configStatusIcons",
        "valueBundle": {
            "managedProperty": [{
                "key": "batteryStatusIcon",
                "valueString": "1"
            }, {
                "key": "bluetoothStatusIcon",
                "valueString": "1"
            }, {
                "key": "cellularStatusIcon",
                "valueString": "1"
            }, {
                "key": "ethernetStatusIcon",
                "valueString": "1"
            }, {
                "key": "vpnStatusIcon",
                "valueString": "2"
            }, {
                "key": "wiFiStatusIcon",
                "valueString": "1"
            }, {
                "key": "sipStatusIcon",
                "valueString": "1"
            }, {
                "key": "settingsFragmentsStatusIcons",
                "valueString": "2"
            }, {
                "key": "settingsFragmentAudioPanel",
                "valueString": "2"
            }]
        }
    }, {
        "key": "configDesktopShortcuts",
        "valueBundle": {
            "managedProperty": [{
                "key": "shortcutUserControl",
                "valueString": "2"
            }, {
                "key": "sortShortcuts",
                "valueString": "1"
            }, {
                "key": "shortcutImportFile",
                "valueString": "/enterprise/usr/zwc/shortcuts.txt"
            }]
        }
    }, {
        "key": "configureWallpaper",
        "valueBundle": {
            "managedProperty": [{
                "key": "wallpaperPath",
                "valueString": "/enterprise/usr/zwc/wallpaper.png"
            }, {
                "key": "userControl",
                "valueString": "2"
            }]
        }
    }, {
        "key": "configAppBehavior",
        "valueBundle": {
            "managedProperty": [{
                "key": "appCriteria",
                "valueBundleArray": [{
                    "managedProperty": [{
                        "key": "autoMovePackagename",
                        "valueString": "com.symbol.enterprisebrowser"
                    }, {
                        "key": "appBehaviorActivityname",
                        "valueString": ""
                    }, {
                        "key": "dockingCondition",
                        "valueBundle": {
                            "managedProperty": [{
                                "key": "dockingAction",
                                "valueString": "2"
                            }, {
                                "key": "dockingWindowState",
                                "valueString": "2"
                            }]
                        }
                    }, {
                        "key": "undockingCondition",
                        "valueBundle": {
                            "managedProperty": [{
                                "key": "undockingAction",
                                "valueString": "3"
                            }]
                        }
                    }, {
                        "key": "accessibilityOptions",
                        "valueBundle": {
                            "managedProperty": [{
                                "key": "accessibilityAllApps",
                                "valueString": "1"
                            }, {
                                "key": "accessibilityCreateShortcut",
                                "valueString": "1"
                            }, {
                                "key": "accessibilityLaunchShortcut",
                                "valueString": "1"
                            }, {
                                "key": "accessibilityTaskbarMoveToDesktop",
                                "valueString": "1"
                            }, {
                                "key": "accessibilityTaskbarMoveToDevice",
                                "valueString": "1"
                            }, {
                                "key": "taskbarIcon",
                                "valueString": "1"
                            }]
                        }
                    }, {
                        "key": "taskbarImmersiveMode",
                        "valueString": "2"
                    }]
                }, {
                    "managedProperty": [{
                        "key": "autoMovePackagename",
                        "valueString": "com.android.chrome"
                    }, {
                        "key": "appBehaviorActivityname",
                        "valueString": ""
                    }, {
                        "key": "dockingCondition",
                        "valueBundle": {
                            "managedProperty": [{
                                "key": "dockingAction",
                                "valueString": "3"
                            }, {
                                "key": "dockingWindowState",
                                "valueString": "2"
                            }]
                        }
                    }, {
                        "key": "undockingCondition",
                        "valueBundle": {
                            "managedProperty": [{
                                "key": "undockingAction",
                                "valueString": "1"
                            }]
                        }
                    }, {
                        "key": "accessibilityOptions",
                        "valueBundle": {
                            "managedProperty": [{
                                "key": "accessibilityAllApps",
                                "valueString": "1"
                            }, {
                                "key": "accessibilityCreateShortcut",
                                "valueString": "2"
                            }, {
                                "key": "accessibilityLaunchShortcut",
                                "valueString": "1"
                            }, {
                                "key": "accessibilityTaskbarMoveToDesktop",
                                "valueString": "1"
                            }, {
                                "key": "accessibilityTaskbarMoveToDevice",
                                "valueString": "2"
                            }, {
                                "key": "taskbarIcon",
                                "valueString": "1"
                            }]
                        }
                    }, {
                        "key": "taskbarImmersiveMode",
                        "valueString": "1"
                    }]
                }]
            }]
        }
    }, {
        "key": "captureScreenshot",
        "valueString": "2"
    }, {
        "key": "DefaultSIP",
        "valueBundle": {
            "managedProperty": [{
                "key": "sipPackagename",
                "valueString": "com.google.android.inputmethod.latin"
            }, {
                "key": "sipActivityname",
                "valueString": "com.android.inputmethod.latin.LatinIME"
            }]
        }
    }, {
        "key": "TaskbarCapability",
        "valueBundle": {
            "managedProperty": [{
                "key": "AllAppsButton",
                "valueString": "1"
            }, {
                "key": "DisplayMobileApps",
                "valueString": "1"
            }]
        }
    }, {
        "key": "DeviceCapability",
        "valueBundle": {
            "managedProperty": [{
                "key": "DimmingMobileScreen",
                "valueString": "1"
            }]
        }
    }, {
        "key": "persistConfiguration",
        "valueString": "1"
    }, {
        "key": "resetConfiguration",
        "valueString": "2"
    }, {
        "key": "configurationMode",
        "valueString": "Immediately"
    }, {
        "key": "appLaunchOrientationMode",
        "valueString": "2"
    }, {
        "key": "zwcConfigurationVersion",
        "valueString": "2026-Q2-r1"
    }]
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
