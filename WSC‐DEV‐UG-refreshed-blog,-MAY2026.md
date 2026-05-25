
## Table of content
- Introduction
- Supported OS and available versions
- An overview of all the WSC-related SDKs (and this blog's focus)
- Understanding how WSC gets configured
- How developers can apply configurations
  - the Delegation Scope path
  - the Secure Storage Manager path
- A deep dive into all v7.1's configurable settings
- A deep dive into WSC Desktop Shortcuts
- AI Skills to streamline WSC configuration generation and auditing
- Supporting developers to work with large screens
- Zebra Techdocs documentation

<br>  

## Introduction
This blog is an annex to the Zebra Workstation Connect [User Guide for Developers](https://docs.zebra.com/us/en/solutions/workstation-connect/zebra-workstation-connect-developer-guide/c-wsc-dev-guide.html) and the [Administrator Guide](https://docs.zebra.com/us/en/solutions/workstation-connect/zebra-workstation-connect-administrator-s-guide/c-wsc-admin-guide.html)
 
It aims to support developers with a few annotated sample projects
- [https://github.com/ZebraDevs/WSC-DEV-UG-SampleApp](https://github.com/ZebraDevs/WSC-DEV-UG-SampleApp) (Java `MAY 2026 UPDATED`)
- [https://github.com/ZebraDevs/WSC-MAUI-SampleApp](https://github.com/ZebraDevs/WSC-MAUI-SampleApp) (.NET MAUI, C#)
- [https://github.com/ZebraDevs/WSC-FLUTTER-SampleApp](https://github.com/ZebraDevs/WSC-FLUTTER-SampleApp) (Flutter, Dart/Java)




 
<br>

## Workstation Connect (WSC) supported OS versions

At the time of writing this blog's update (May 2026), WSC 7.1 is publicly available. Learn more about this latest version by reading its [Release Notes](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/release-notes/0001/release-notes-zebra-workstation-connect-7-1.pdf).

The list of supported models grew significantly since this first blog's issue in January 2024 and now includes

<img width="679" height="489" alt="image" src="https://github.com/user-attachments/assets/ebdcac50-4c44-418b-961a-d58021d5372a" />

Remember, however, that v7.1 is the last to support Android 13!

Also, starred (*) models additionally require the Mobility DNA Enterprise License.

Get the WSC launcher from [https://www.zebra.com/us/en/support-downloads/software/productivity-apps/workstation-connect.html ](https://www.zebra.com/us/en/support-downloads/software/productivity-apps/workstation-connect.html)

<br> 

## An overview of all the WSC-related SDKs
Here is a general diagram of all WSC-related SDKs.

- This blog's focus is on the WSC Configuration (number 1 in the sketch)
- For the QR Code generation (number 2), look here [https://github.com/ZebraDevs/ZEC500-DEV-UG-SampleApp](https://github.com/ZebraDevs/ZEC500-DEV-UG-SampleApp) and [this blog post on the wireless connection workflow](https://developer.zebra.com/blog/zec500-series-enterprise-computer-developers-user-guide-sampleapp-wireless-connection-workflow)
- For the Zebra Pairing App APIs (number 3), the reference is [ The ZEC500 Zebra Pairing App APIs](https://developer.zebra.com/blog/zec500-pairing-app-configuration-apis)
- Number 4 is covered by [the ZWDS API Blog post](https://developer.zebra.com/blog/zec500-mastering-zebra-wireless-display-service-api)


<img width="900" height="518" alt="image" src="https://github.com/user-attachments/assets/fa2a41a5-bf4d-418b-b842-b36b2e7821f3" />



<br>

## How WSC gets configured

WSC is configured using a JSON configuration file that contains all the restrictions to be applied.

This is an example of a JSON Configuration file

![image](https://github.com/NDZL/-blog-WSC-DEV-UG/assets/11386676/c12db127-00d6-480a-a943-5e962868d4d3)

In the example above, the feature with value=1 gets enabled, and those with value=2 get disabled.

Here you can compare the original launcher (left) and how the launcher appears after the configuration is applied (right)

![image](https://github.com/NDZL/-blog-WSC-DEV-UG/assets/11386676/2dd379b0-ec3c-4665-aa25-766517bb75eb)

The *All apps* button is disabled, and the apps running on the mobile display are not listed


Developers have two options to transfer the configuration to WSC: via a Delegation Scope and Secure Storage Manager (SSM).

<br> 

   ### Applying a configuration through the Delegation Scope path

#### THE ADMINSTRATOR LANE
- The delegation scope to use is ```delegation-zebra-workstation connect-api-access-configuration-service```
- Your Administrator needs to permit your application to call the service associated with that delegation scope. To do so, the following MX feature must be used, e.g. via Stagenow

    ![image](https://github.com/NDZL/-blog-WSC-DEV-UG/assets/11386676/b8ec45c2-c4a8-427f-b837-05d83178c3c8)

- The Service Identifier is the delegation scope name as shared above
- The Caller Package Name is your ```applicationID``` as it appears the in module's `build.gradle` file. 
  e.g. <img width="332" height="23" alt="image" src="https://github.com/user-attachments/assets/6a28b935-0548-494d-834d-b637be6dc1ac" />

- The Caller Signature is your app's public signature. You can extract it e.g., with [https://techdocs.zebra.com/emdk-for-android/latest/samples/sigtools/](https://techdocs.zebra.com/emdk-for-android/latest/samples/sigtools/)

Here is the syntax to use 

`java -jar SigTools.jar GetCert -INFORM APK -OUTFORM DER -IN app-debug.apk -OUTFILE appSignature.crt`

Replace the _app-debug.apk_ with the actual APK name.


#### THE DEVELOPER LANE 
- ensure that in your project AIDL interfacing is enabled
  
  <img width="171" height="73" alt="image" src="https://github.com/user-attachments/assets/5e84ec99-3eb0-4944-8efb-2d3dc486446a" />

- add the following AIDL to your project, keeping the name and package name unchanged [(GitHub reference)](https://github.com/ZebraDevs/WSC-DEV-UG-SampleApp/blob/b307fcecfdc33f7beac68ff04cc5ee2a12bd1f97/app/src/main/aidl/com/zebra/valueadd/IZVAService.aidl#L8)

    <img width="361" height="412" alt="image" src="https://github.com/user-attachments/assets/fdbb9496-d93d-4d38-9b2c-f11f29bc690d" />

    ![image](https://github.com/NDZL/-blog-WSC-DEV-UG/assets/11386676/6d5bbec9-6c4a-4f2e-8bc4-7b6be025e5af)

- then implement a ```ServiceConnection``` interface and in the ```onServiceConnected``` get an instance of the service binder ```iServiceBinder = com.zebra.valueadd.IZVAService.Stub.asInterface(service);```
- in the ```onStart``` method you can finally bind the WSC service by calling [(Github reference)](https://github.com/ZebraDevs/WSC-DEV-UG-SampleApp/blob/b307fcecfdc33f7beac68ff04cc5ee2a12bd1f97/app/src/main/java/com/zebra/wsc_exerciser/HDLauncherActivity.java#L156)

    ```
      private void bindtoZVAService() {
        Intent intent = new Intent("com.zebra.workstationconnect.release");
        intent.setClassName("com.zebra.workstationconnect.release", "com.zebra.workstationconnect.DeviceManagementService");
        bindService(intent, this, BIND_AUTO_CREATE);
    }
  ```
- eventually, the configuration gets transferred to the equipment by calling one single API [(See here)](https://github.com/ZebraDevs/WSC-DEV-UG-SampleApp/blob/b307fcecfdc33f7beac68ff04cc5ee2a12bd1f97/app/src/main/java/com/zebra/wsc_exerciser/HDLauncherActivity.java#L113)
    `iServiceBinder.processZVARequest( JSON Configuration string ) `

<br> 

### Applying a configuration through the SSM path

This method is described in the [WSC Administrator's Guide](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/wsc-ag-en.pdf), on page 48 

[Refer to this code sction](https://github.com/ZebraDevs/WSC-DEV-UG-SampleApp/blob/b307fcecfdc33f7beac68ff04cc5ee2a12bd1f97/app/src/main/java/com/zebra/wsc_exerciser/HDLauncherActivity.java#L188)
- Create the desired configuration as a JSON string
- Persist it as a file in a folder that can be accessed by any apps
- Feed the file to SSM using this target URI
    `com.zebra.workstationconnect.release/enterprise/workstation_connect_config.txt`

To learn how SSM works with files, refer to [https://techdocs.zebra.com/ssm/1-1/guide/share-files/](https://techdocs.zebra.com/ssm/1-1/guide/share-files/)

<br> 

## A deep dive into all v7.1's configurable settings
Here is the full list of the configurable settings


### 1. Top-level configurations

| # | Restriction | Key | Key type | Allowed values | Sample Value |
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

### 2. Bundled configurations

#### 2.1 Desktop UI Elements — bundle key `configDesktopUIElements`

| Restriction | Key | Allowed values | Sample Value |
|---|---|---|---|
| Shortcuts | `DesktopUIShortcuts` | `do not change`, `1`=Show, `2`=Hide | `{ "key": "DesktopUIShortcuts", "valueString": "2" }` |
| Wallpaper | `DesktopUIWallpaper` | same | `{ "key": "DesktopUIWallpaper", "valueString": "2" }` |
| Launcher Context Menu | `DesktopUIHomeContextMenu` | same | `{ "key": "DesktopUIHomeContextMenu", "valueString": "2" }` |
| Taskbar | `DesktopUITaskBar` | same | `{ "key": "DesktopUITaskBar", "valueString": "2" }` |
| Export managed configurations | `ExportConfigMenu` | same | `{ "key": "ExportConfigMenu", "valueString": "2" }` |



#### 2.2 Status icons — bundle key `configStatusIcons`

| Restriction | Key | Allowed values | Sample Value |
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


#### 2.3 Desktop shortcuts — bundle key `configDesktopShortcuts`

| Restriction | Key | Allowed values | Sample Value |
|---|---|---|---|
| Shortcut sorting | `sortShortcuts` | `do not change`, `1`=Alphabetical, `2`=Time/date added | `{ "key": "sortShortcuts", "valueString": "1" }` |
| Shortcut import file | `shortcutImportFile` | string (full device path) | `{ "key": "shortcutImportFile", "valueString": "/data/local/tmp/shortcuts.txt" }` |
| User control over shortcuts | `shortcutUserControl` | `do not change`, `1`=Allow, `2`=Disallow | `{ "key": "shortcutUserControl", "valueString": "2" }` |

#### 2.4 Wallpaper — bundle key `configureWallpaper`

| Restriction | Key | Allowed values | Sample Value |
|---|---|---|---|
| Wallpaper image path | `wallpaperPath` | string (device path & filename) | `{ "key": "wallpaperPath", "valueString": "/data/local/tmp/wallpaper.png" }` |
| User control of wallpaper | `userControl` | `do not change`, `1`=Allow, `2`=Disallow | `{ "key": "userControl", "valueString": "2" }` |


#### 2.5 Application behaviors — bundle key `configAppBehavior` → `appCriteria` (`bundle_array`) → `appBehavior`

This is a repeating group: one `appBehavior` entry per package the admin wants to control.

| Restriction | Key | Allowed values | Sample Value |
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

Since the Application Behavior menus are more complex than others, here is a sample reference for that

#### Combined sample (one entry that launches Enterprise Browser maximized on dock and moves it back to the device on undock, with full user access):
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

#### Parameters explanation

  <img width="1023" height="234" alt="image" src="https://github.com/user-attachments/assets/b80dbcf4-e7d9-4bdb-9c59-359b9249d721" />

  <img width="828" height="102" alt="image" src="https://github.com/user-attachments/assets/5e3c5717-5676-495f-be26-c1b4c6a13733" />

  <img width="1011" height="249" alt="image" src="https://github.com/user-attachments/assets/b4f11356-3ea8-43c8-8001-bca65f163881" />



#### 2.6 Default SIP — bundle key `DefaultSIP`

| Restriction | Key | Key Type | Sample Value |
|---|---|---|---|
| Package name | `sipPackagename` | string | `{ "key": "sipPackagename", "valueString": "com.google.android.inputmethod.latin" }` |
| Class name  | `sipActivityname` | string | `{ "key": "sipActivityname", "valueString": "com.android.inputmethod.latin.LatinIME" }` |


#### 2.7 Taskbar — bundle key `TaskbarCapability`

| Restriction | Key | Allowed values | Sample Value |
|---|---|---|---|
| All Apps Button | `AllAppsButton` | `statusIcon_settings_values` (`1`=Enable, `2`=Disable) | `{ "key": "AllAppsButton", "valueString": "2" }` |
| Mobile App Icons | `DisplayMobileApps` | `statusIcon_values` (`1`=Show, `2`=Hide) | `{ "key": "DisplayMobileApps", "valueString": "2" }` |


#### 2.8 Device behaviors — bundle key `DeviceCapability`

| Restriction | Key | Allowed values | Sample Value |
|---|---|---|---|
| Screen dimming | `DimmingMobileScreen` | `do not change`, `1`=Turn On, `2`=Turn Off | `{ "key": "DimmingMobileScreen", "valueString": "1" }` |




<br> 

## A deep dive into the Desktop Shortcuts

To dynamically manage an app shortcut that appears on the secondary launcher, do the following
- manually create a set of shortcuts and export them by right-clicking the mouse on the launcher's free space. Shortcuts get exported in the `/enterprise/usr/Export_Shortcuts_DATE-TIME.txt` file. The shortcuts are persisted as JSON values.

    ![image](https://github.com/NDZL/-blog-WSC-DEV-UG/assets/11386676/614b7f7a-abe8-4cab-b27d-d9c96ff9e385)

- in the Config.json file use the `shortcutImportFile` API, which is part of the `configDesktopShortcuts` key
- as a value, pass the exported shortcuts
    - be mindful to escape with a backslash `\` the imported JSON shortcuts

    ![image](https://github.com/NDZL/-blog-WSC-DEV-UG/assets/11386676/7184682a-f59c-41f1-a46c-74af4bab3574)

    - you can drop the `checksum` key if you edit the shortcuts since this field is optional

      ![image](https://github.com/NDZL/-blog-WSC-DEV-UG/assets/11386676/06c56193-d071-4dda-9c6f-12adc55416ad)


### Escaping JSON
The previous example shows that you need to embed a JSON structure into the main JSON configuration. To do that, you must _escape_ the inner JSON string. A way to easily achieve this is using online services such as [json-escape](https://www.freeformatter.com/json-escape.html)


### Working with files

Preferably, work with public folders like `/data/local/tmp/`

Here is how to drop a file in a public folder (e.g. copying a wallpaper image and changing reading permissions)

```
   cp /sdcard/wallpmay7.png /data/local/tmp/wallpmay7.png
   chmod 644 /data/local/tmp/wallpmay7.png
```


<br> 

## AI Skills for WSC
The goal here is to easily answer questions like
- [GENERATE]
  “How can I prevent end users from taking screenshots of the WSC launcher?” 
- [TROUBLESHOOT]
  “What’s wrong with this configuration, e.g., {“abc”:123}?” 
- [AUDIT]
  “Is the following configuration compliant with documentation?”

A genAI agent can help you with this through _skills_

### Understanding Skills
AI skills are 
- Modular, reusable capabilities, in the form of readable text
- That define how an AI system performs specific tasks
- It’s a source of truth for AI
- Think as if skills were a subject’s cheat-sheet

### Downloading skills
Public/private workflow (valid while skill are _beta_)
- [https://github.com/NDZL/skills](https://github.com/NDZL/skills)

Internal reference for Zebras
- [wsc-json-skill-v1.0beta.md​](https://zebra.sharepoint.com/:t:/s/TheZebraDeveloperExperience-CTO-VisionSDKDev/IQAqKhCvE8pzSK5AVPL3PEvlAbpYlbjh62y-RjFp0q6pCxU?e=WcBv86)
- [wsc-json-skill-gpt55-v.1beta.md​](https://zebra.sharepoint.com/:t:/s/TheZebraDeveloperExperience-CTO-VisionSDKDev/IQBby_qHAamTT6qon3IBE_YEAYDC9Cxq2DclTsOwXxudrZU?e=w7W7Z8)
- [wsc-json-skill-opus47-v1.2beta.md](https://zebra.sharepoint.com/:t:/s/TheZebraDeveloperExperience-CTO-VisionSDKDev/IQAXY3KT6vbES6BMRPPoNhOLAdqL1s_iByJ3gr8TESoRXqQ?e=xQ0v9S)

### Putting skills to the test

- Open a new chat window and switch off the corporate connectors 
- Download a skill in your local folder, then drag and drop it to the chat 

  <img width="684" height="367" alt="image" src="https://github.com/user-attachments/assets/08d32008-20f9-48bf-8dae-9aeb99f48494" /> 

- Enter a prompt, e.g. ​
_“Using the attached SKILL, generate a WSC JSON configuration that prevents end-users from taking screenshots and modifying the audio volume. Also, block any access to the apps menu.”​_

  <img width="500" height="186" alt="image" src="https://github.com/user-attachments/assets/f9598967-4ff5-4000-b001-d153111e3e47" />

#### Check out the response

  <img width="738" height="580" alt="image" src="https://github.com/user-attachments/assets/70821e9c-b27c-4cff-ae58-cca5a69e1976" />

#### Trap questions

  <img width="807" height="568" alt="image" src="https://github.com/user-attachments/assets/036bb842-2e4d-4fbd-bb97-dc081a9305fd" />

#### Auditing or troubleshooting existing configurations

 
  <img width="751" height="442" alt="image" src="https://github.com/user-attachments/assets/09ccca56-56d3-49e6-83f3-315bbfbc5c35" />

<br>

  <img width="675" height="207" alt="image" src="https://github.com/user-attachments/assets/d7536f45-4bba-4e9e-81d7-55979ad7a720" />

<br>

  <img width="669" height="307" alt="image" src="https://github.com/user-attachments/assets/6ad9ce96-a0ac-4dc8-8b4b-7352b3217c9e" />



### App links
Embedding an app link requires the app's package name and its main activity reference.

To get such information, this is the workflow
- List all the device's packages: `adb shell pm list packages > allPackages.txt`. The result is saved to a file.
- Review the generated file, searching for the target app's package and take note of it. E.g. 'com.zebra.licenseuiapp'
- Generate the _launch intent_ for that package name: `adb shell "cmd package resolve-activity --brief com.zebra.licenseuiapp | tail -n 1"`
- Take note of the resulting string. e.g. `com.zebra.licenseuiapp/.ui.launch.LaunchActivity`
- Use that string in the prompt.
  `create a JSON configuration file [...]  that places a link to com.zebra.licenseuiapp/.ui.launch.LaunchActivity on the desktop`
- GenAI and the skill will generate the proper restriction. i.e.
  ```
  "key": "shortcutImportFile",
                        "valueString": "[{\"addedDatetime\":1778345710000,\"appInfo\":{\"activityName\":\"com.zebra.licenseuiapp.ui.launch.LaunchActivity\",\"iconImageString\":null,\"imagePath\":null,\"packageName\":\"com.zebra.licenseuiapp\"},\"groupInfo\":null,\"id\":\"sc2026.05.07.17:35:10.a1b2c3\",\"modifiedDatetime\":0,\"shortcutInfo\":null,\"type\":\"application\"}]"
  ```



<br> 

## Large Screens recommendations and APIs

A thorough introduction to Zebra Workstation Connect from an app development perspective is also found in the Zebra DevCon 2023 archive. For slides and videos, visit

- [**SLIDES DECK**](https://www.zebra.com/content/dam/zebra_dam/en/presentation/customer-facing/zebra-devcon2023-presentation-customer-facing-workstation-connect-nicola-de-zolt-en-us.pdf)
- [**RECORDING**](https://www.zebra.com/content/dam/zebra_dam/en/video/web-production/zebra-devcon2023-video-website-emc-power-pos-and-workstations-with-workstation-connect-nicola-de-zolt-en-us.mp4)


<br> 


## Techdocs Documentation and Roadmap
 
- Workstation Connect is also documented here [https://techdocs.zebra.com/zwc/latest/api/](https://techdocs.zebra.com/zwc/latest/api/)

- For Enterprise Browser APIs, refer to 
[https://techdocs.zebra.com/enterprise-browser/latest/guide/zwc/#apisforzwc ](https://techdocs.zebra.com/enterprise-browser/latest/guide/zwc/#apisforzwc )

<sup><sub>v1.1</sub></sup>

