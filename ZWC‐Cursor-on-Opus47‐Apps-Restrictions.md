# Zebra Workstation Connect — App Restrictions Reference Table

Each row is one `<restriction>` declared in `app_restrictions.xml`. Titles, descriptions and decoded values come from `strings.xml`. The "Copy-paste JSON" column gives a snippet whose shape matches the JSON files in `assets/` (Google `androidenterprise#managedConfiguration` schema).

## How to use the JSON snippets

Wrap any combination of snippets in this top-level template:

```json
{
    "kind": "androidenterprise#managedConfiguration",
    "productId": "com.zebra.workstationconnect.release",
    "managedProperty": [ /* paste top-level snippets here, comma-separated */ ]
}
```

- Rows whose **XML key** column shows a single key (no `→`) are **top-level**: paste the snippet directly into the outer `managedProperty` array.
- Rows whose XML key shows `parent → child` are **bundle children**: paste the child snippet into the *parent bundle's* inner `managedProperty` array. The parent's "skeleton" row right above each group shows where children go.
- For any choice value listed as `do not change`, omit the row instead of writing it — the result is the same and the payload stays small.
- All values are passed as JSON **strings** (`valueString`), even when they look numeric; that is what the schema requires.

---

## Reference table

| #  | Setting (UI title) | XML key (parent → child) | Type | Description | Allowed values | Copy-paste JSON |
|----|--------------------|--------------------------|------|-------------|----------------|------------------|
| 1  | Desktop orientation | `desktopOrientation` | choice | Select the orientation of content displayed on an external monitor. | `do not change`, `0`=Landscape (no rotation), `1`=Portrait (90° left), `2`=Landscape inverted (180°), `3`=Portrait inverted (270°) | `{"key":"desktopOrientation","valueString":"0"}` |
| 2  | Resolution and Size Mode | `resolutionAndSizeMode` | choice | Select whether to automatically determine native resolution and screen size of external monitor (if possible) or to provide values manually. | `do not change`, `1`=Manual, `2`=Automatic | `{"key":"resolutionAndSizeMode","valueString":"1"}` |
| 3  | Desktop resolution | `desktopResolution` | choice | Select the resolution of content displayed on an external monitor. | `do not change`, `800,600,320,0`, `1024,600,320,1`, `1024,768,320,2`, `1280,720,320,3`, `1280,800,320,4`, `1280,1024,240,5`, `1366,768,240,6`, `1440,900,240,7`, `1600,900,200,8`, `1680,1050,200,9`, `1920,1080,200,10`, `1920,1200,200,11`, `2560,1440,200,12` | `{"key":"desktopResolution","valueString":"1920,1080,200,10"}` |
| 4  | Screen size (inches) | `desktopCustomDensityScreenSize` | string | Enter the diagonal screen size (in inches) of the external monitor to be used. Resolution and monitor size are used to optimize the pixel density setting for the best user experience. | free-text decimal | `{"key":"desktopCustomDensityScreenSize","valueString":"23.8"}` |
| 5  | **Desktop UI Elements** *(bundle skeleton)* | `configDesktopUIElements` | bundle | Open to configure Desktop UI Elements on the secondary screen. | — | `{"key":"configDesktopUIElements","valueBundle":{"managedProperty":[ /* children 5a–5e */ ]}}` |
| 5a | Shortcuts | `configDesktopUIElements → DesktopUIShortcuts` | choice | Select whether shortcuts are displayed on the secondary screen. | `do not change`, `1`=Show, `2`=Hide | `{"key":"DesktopUIShortcuts","valueString":"1"}` |
| 5b | Wallpaper | `configDesktopUIElements → DesktopUIWallpaper` | choice | Select whether wallpaper is displayed on the secondary screen. | `do not change`, `1`=Show, `2`=Hide | `{"key":"DesktopUIWallpaper","valueString":"1"}` |
| 5c | Launcher Context Menu | `configDesktopUIElements → DesktopUIHomeContextMenu` | choice | Select whether to display a Context Menu when right-clicking on the desktop. | `do not change`, `1`=Show, `2`=Hide | `{"key":"DesktopUIHomeContextMenu","valueString":"2"}` |
| 5d | Taskbar | `configDesktopUIElements → DesktopUITaskBar` | choice | Select whether a Taskbar is displayed on the secondary screen. | `do not change`, `1`=Show, `2`=Hide | `{"key":"DesktopUITaskBar","valueString":"1"}` |
| 5e | Export managed configurations | `configDesktopUIElements → ExportConfigMenu` | choice | Select whether to display an option to save the current set of managed configurations on this device to a file. | `do not change`, `1`=Show, `2`=Hide | `{"key":"ExportConfigMenu","valueString":"2"}` |
| 6  | Freeform windows | `FreeformWindows` | choice | Select whether apps on the secondary screen run within a movable, resizable window. | `do not change`, `1`=Turn On, `2`=Turn Off | `{"key":"FreeformWindows","valueString":"1"}` |
| 7  | **Status icons** *(bundle skeleton)* | `configStatusIcons` | bundle | Open to configure the display of status icons on the desktop taskbar. | — | `{"key":"configStatusIcons","valueBundle":{"managedProperty":[ /* children 7a–7i */ ]}}` |
| 7a | Battery | `configStatusIcons → batteryStatusIcon` | choice | Select whether to display Battery status icon. | `do not change`, `1`=Show, `2`=Hide | `{"key":"batteryStatusIcon","valueString":"1"}` |
| 7b | Bluetooth | `configStatusIcons → bluetoothStatusIcon` | choice | Select whether to display Bluetooth status icon. | `do not change`, `1`=Show, `2`=Hide | `{"key":"bluetoothStatusIcon","valueString":"1"}` |
| 7c | Cellular | `configStatusIcons → cellularStatusIcon` | choice | Select whether to display Cellular status icon. | `do not change`, `1`=Show, `2`=Hide | `{"key":"cellularStatusIcon","valueString":"2"}` |
| 7d | Ethernet | `configStatusIcons → ethernetStatusIcon` | choice | Select whether to display Ethernet status icon. | `do not change`, `1`=Show, `2`=Hide | `{"key":"ethernetStatusIcon","valueString":"1"}` |
| 7e | VPN | `configStatusIcons → vpnStatusIcon` | choice | Select whether to display VPN status icon. | `do not change`, `1`=Show, `2`=Hide | `{"key":"vpnStatusIcon","valueString":"1"}` |
| 7f | Wi-Fi | `configStatusIcons → wiFiStatusIcon` | choice | Select whether to display Wi-Fi status icon. | `do not change`, `1`=Show, `2`=Hide | `{"key":"wiFiStatusIcon","valueString":"1"}` |
| 7g | SIP | `configStatusIcons → sipStatusIcon` | choice | Select whether to display Soft Input Panel (SIP) icon. | `do not change`, `1`=Show, `2`=Hide | `{"key":"sipStatusIcon","valueString":"2"}` |
| 7h | Settings UI from icons | `configStatusIcons → settingsFragmentsStatusIcons` | choice | Select whether to launch the corresponding settings UI when clicking on a status icon. | `do not change`, `1`=Enable, `2`=Disable | `{"key":"settingsFragmentsStatusIcons","valueString":"2"}` |
| 7i | Audio settings from panel | `configStatusIcons → settingsFragmentAudioPanel` | choice | Select whether to launch Audio settings UI when clicking on the "See more" link in Audio panel. | `do not change`, `1`=Enable, `2`=Disable | `{"key":"settingsFragmentAudioPanel","valueString":"2"}` |
| 8  | **Desktop shortcuts** *(bundle skeleton)* | `configDesktopShortcuts` | bundle | Open to configure shortcuts on the desktop. | — | `{"key":"configDesktopShortcuts","valueBundle":{"managedProperty":[ /* children 8a–8c */ ]}}` |
| 8a | User control | `configDesktopShortcuts → shortcutUserControl` | choice | Select whether the device user is allowed to change or add app shortcuts. | `do not change`, `1`=Allow, `2`=Disallow | `{"key":"shortcutUserControl","valueString":"2"}` |
| 8b | Shortcut sorting | `configDesktopShortcuts → sortShortcuts` | choice | Select the sort order for the shortcuts on the desktop. | `do not change`, `1`=Alphabetical, `2`=Time/date added | `{"key":"sortShortcuts","valueString":"1"}` |
| 8c | Shortcut import file | `configDesktopShortcuts → shortcutImportFile` | string | Paste the contents of a shortcuts file previously exported from ZWC desktop. Also accepts path and file name of the same file in the device file system. | free-text (file contents or device path) | `{"key":"shortcutImportFile","valueString":"/enterprise/usr/zwc/shortcuts.txt"}` |
| 9  | **Wallpaper** *(bundle skeleton)* | `configureWallpaper` | bundle | Open to configure wallpaper image and control manual configuration. | — | `{"key":"configureWallpaper","valueBundle":{"managedProperty":[ /* children 9a–9b */ ]}}` |
| 9a | Wallpaper path | `configureWallpaper → wallpaperPath` | string | Enter the device path and file name of the image file to set as desktop wallpaper or leave blank for default wallpaper. | free-text path | `{"key":"wallpaperPath","valueString":"/enterprise/usr/zwc/wallpaper.png"}` |
| 9b | User control | `configureWallpaper → userControl` | choice | Select whether device user can change the wallpaper manually through desktop UI. | `do not change`, `1`=Allow, `2`=Disallow | `{"key":"userControl","valueString":"2"}` |
| 10  | **Application behaviors** *(bundle skeleton)* | `configAppBehavior → appCriteria` | bundle / bundle_array | Open to configure various non-default application behaviors. `appCriteria` is a repeating group — one entry per package. | — | `{"key":"configAppBehavior","valueBundle":{"managedProperty":[{"key":"appCriteria","valueBundleArray":[ /* one entry per app, see 10a–10k */ ]}]}}` |
| 10a | Package name | `appCriteria[].autoMovePackagename` | string | Enter the package name of the app for which to define action(s) and/or device-user access. | free-text Android package name | `{"key":"autoMovePackagename","valueString":"com.symbol.enterprisebrowser"}` |
| 10b | Activity name | `appCriteria[].appBehaviorActivityname` | string | Optional: Enter a specific activity name to limit action(s) and/or device-user access to that activity. Leave blank to launch main activity at un/docking and/or allow device-user access to all activities. Also applies to wireless dis/connection. | free-text class name, blank for default | `{"key":"appBehaviorActivityname","valueString":""}` |
| 10c | On Docking → Action | `appCriteria[].dockingCondition.dockingAction` | choice | Select Action of the application. Also applies to wireless connection. | `1`=Stop, `2`=Launch, `3`=Move | `{"key":"dockingCondition","valueBundle":{"managedProperty":[{"key":"dockingAction","valueString":"2"}]}}` |
| 10d | On Docking → Window state | `appCriteria[].dockingCondition.dockingWindowState` | choice | Select how application would look like when launched or moved. Only applies to Launch and Move actions. | `1`=Minimize, `2`=Maximize, `3`=Restore | `{"key":"dockingCondition","valueBundle":{"managedProperty":[{"key":"dockingWindowState","valueString":"2"}]}}` |
| 10e | On Undocking → Action | `appCriteria[].undockingCondition.undockingAction` | choice | Select undocking Action for the app's main activity; apps not stopped are run in device foreground. Also applies to wireless disconnection. | `1`=Stop, `2`=Launch, `3`=Move | `{"key":"undockingCondition","valueBundle":{"managedProperty":[{"key":"undockingAction","valueString":"3"}]}}` |
| 10f | Device-user Access → All Apps | `appCriteria[].accessibilityOptions.accessibilityAllApps` | choice | Select whether the device user can launch all/specified activity for the app from the Desktop All Apps panel. | `1`=Allow, `2`=Disallow | `{"key":"accessibilityAllApps","valueString":"1"}` |
| 10g | Device-user Access → Create Shortcut | `appCriteria[].accessibilityOptions.accessibilityCreateShortcut` | choice | Select whether the device user can access all/specified activity for the app to be added as a Shortcut. | `1`=Allow, `2`=Disallow | `{"key":"accessibilityCreateShortcut","valueString":"1"}` |
| 10h | Device-user Access → Launch Shortcut | `appCriteria[].accessibilityOptions.accessibilityLaunchShortcut` | choice | Select whether the device user can launch all/specified activity for the app via a Desktop Shortcut. | `1`=Allow, `2`=Disallow | `{"key":"accessibilityLaunchShortcut","valueString":"1"}` |
| 10i | Device-user Access → Taskbar Move to Desktop | `appCriteria[].accessibilityOptions.accessibilityTaskbarMoveToDesktop` | choice | Select whether the device user can move all/specified activity for the app from the Mobile Device to the Desktop from the Taskbar. | `1`=Allow, `2`=Disallow | `{"key":"accessibilityTaskbarMoveToDesktop","valueString":"1"}` |
| 10j | Device-user Access → Taskbar Move to Device | `appCriteria[].accessibilityOptions.accessibilityTaskbarMoveToDevice` | choice | Select whether the device user can move all/specified activity for the app from the Desktop to the Mobile Device from the Taskbar. | `1`=Allow, `2`=Disallow | `{"key":"accessibilityTaskbarMoveToDevice","valueString":"1"}` |
| 10k | Device-user Access → Taskbar icon | `appCriteria[].accessibilityOptions.taskbarIcon` | choice | Select whether a taskbar icon is shown for this app when running. | `1`=Show, `2`=Hide | `{"key":"taskbarIcon","valueString":"1"}` |
| 10l | Immersive-mode Taskbar | `appCriteria[].taskbarImmersiveMode` | choice | Select whether the taskbar is shown when an app is running in immersive mode (for apps allowed to do so). | `1`=Show, `2`=Hide | `{"key":"taskbarImmersiveMode","valueString":"2"}` |
| 11 | Screen Capture | `captureScreenshot` | choice | Select whether the device user is permitted to capture a desktop screenshot. | `do not change`, `1`=Allow, `2`=Disallow | `{"key":"captureScreenshot","valueString":"2"}` |
| 12 | **Desktop SIP** *(bundle skeleton)* | `DefaultSIP` | bundle | Open to configure soft input panel for Desktop mode. | — | `{"key":"DefaultSIP","valueBundle":{"managedProperty":[ /* children 12a–12b */ ]}}` |
| 12a | SIP package name | `DefaultSIP → sipPackagename` | string | Enter the package name of the preferred soft input panel to display when docked. Also applies to wireless connection. | free-text Android package name | `{"key":"sipPackagename","valueString":"com.google.android.inputmethod.latin"}` |
| 12b | SIP class name | `DefaultSIP → sipActivityname` | string | Enter the class name of the preferred soft input panel to display when docked. Also applies to wireless connection. | free-text class name | `{"key":"sipActivityname","valueString":"com.android.inputmethod.latin.LatinIME"}` |
| 13 | **Taskbar** *(bundle skeleton)* | `TaskbarCapability` | bundle | Open to configure Taskbar options. | — | `{"key":"TaskbarCapability","valueBundle":{"managedProperty":[ /* children 13a–13b */ ]}}` |
| 13a | All Apps Button | `TaskbarCapability → AllAppsButton` | choice | Select whether clicking the All Apps button displays the All Apps Panel. | `do not change`, `1`=Enable, `2`=Disable | `{"key":"AllAppsButton","valueString":"2"}` |
| 13b | Mobile App Icons | `TaskbarCapability → DisplayMobileApps` | choice | Select whether icons of running mobile apps are displayed. | `do not change`, `1`=Show, `2`=Hide | `{"key":"DisplayMobileApps","valueString":"2"}` |
| 14 | **Device behaviors** *(bundle skeleton)* | `DeviceCapability` | bundle | Open to configure various non-default mobile-device behaviors. | — | `{"key":"DeviceCapability","valueBundle":{"managedProperty":[ /* child 14a */ ]}}` |
| 14a | Screen dimming | `DeviceCapability → DimmingMobileScreen` | choice | Select whether mobile device screen is dimmed while device is docked. Also applies to wireless connection. | `do not change`, `1`=Turn On, `2`=Turn Off | `{"key":"DimmingMobileScreen","valueString":"1"}` |
| 15 | Persistence | `persistConfiguration` | choice | Select whether ZWC configurations should remain on the device following an Enterprise Reset. | `do not change`, `1`=Turn On, `2`=Turn Off | `{"key":"persistConfiguration","valueString":"1"}` |
| 16 | Configuration reset | `resetConfiguration` | choice | Select whether to allow the device user to reset all ZWC settings to their default state. **Note:** mapping is reversed in `strings.xml` — `1`=Enable, `2`=Disable. | `do not change`, `2`=Disable, `1`=Enable | `{"key":"resetConfiguration","valueString":"1"}` |
| 17 | Update behavior | `configurationMode` | choice | Select when the behavior defined by configuration changes are experienced by the device user. Immediate activation is supported only with physical docking. | `do not change`, `OnNextDock`, `Immediately` | `{"key":"configurationMode","valueString":"Immediately"}` |
| 18 | App-launch Orientation | `appLaunchOrientationMode` | choice | Select the orientation in which all apps are launched for the first time on the Desktop (if undefined by the app) or after selecting "Reset and relaunch". | `do not change`, `1`=Portrait, `2`=Landscape | `{"key":"appLaunchOrientationMode","valueString":"2"}` |
| 19 | Version | `zwcConfigurationVersion` | string | Enter a version to identify the config being pushed. | free-text | `{"key":"zwcConfigurationVersion","valueString":"2026-Q2-r1"}` |

---

## Worked example — assembling a payload

The snippet below uses rows **6**, **7a**, **7b**, **11**, **17** and a single-app `appCriteria` entry built from rows **10a**, **10c**, **10d**, **10e**:

```json
{
    "kind": "androidenterprise#managedConfiguration",
    "productId": "com.zebra.workstationconnect.release",
    "managedProperty": [
        { "key": "FreeformWindows", "valueString": "1" },
        { "key": "captureScreenshot", "valueString": "2" },
        { "key": "configurationMode", "valueString": "Immediately" },
        {
            "key": "configStatusIcons",
            "valueBundle": {
                "managedProperty": [
                    { "key": "batteryStatusIcon",   "valueString": "1" },
                    { "key": "bluetoothStatusIcon", "valueString": "1" }
                ]
            }
        },
        {
            "key": "configAppBehavior",
            "valueBundle": {
                "managedProperty": [{
                    "key": "appCriteria",
                    "valueBundleArray": [{
                        "managedProperty": [
                            { "key": "autoMovePackagename", "valueString": "com.symbol.enterprisebrowser" },
                            {
                                "key": "dockingCondition",
                                "valueBundle": {
                                    "managedProperty": [
                                        { "key": "dockingAction",      "valueString": "2" },
                                        { "key": "dockingWindowState", "valueString": "2" }
                                    ]
                                }
                            },
                            {
                                "key": "undockingCondition",
                                "valueBundle": {
                                    "managedProperty": [
                                        { "key": "undockingAction", "valueString": "3" }
                                    ]
                                }
                            }
                        ]
                    }]
                }]
            }
        }
    ]
}
```

This pattern is identical to the files under `assets/` (e.g. `Config_AppBehaviors.json`, `Config_StatusIcons.json`, `Config_DesktopUIElements.json`, `Config_Taskbar.json`).
