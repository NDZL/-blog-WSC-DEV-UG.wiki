# Zebra Workstation Connect — Administrator's Guide (extract)

- **Source:** `wsc-ag-en 2026.pdf` (51 pages)
- **Document:** Zebra Workstation Connect Administrator's Guide
- **Doc number:** MN-004291-16EN Rev. C
- **Document date:** 2026-03-31
- **Publisher:** Zebra Technologies Corporation
- **PDF tooling:** DITA Open Toolkit / Apache FOP 2.11
- **Extracted:** 2026-05-04 (text via `pdftotext`/PyMuPDF; UI field names visually OCR'd from embedded screenshots)

This file consolidates the body text plus the UI labels visible inside the screenshots. The objective is to enumerate every managed configuration that an administrator can set for Zebra Workstation Connect (ZWC).

---

## 1. About this guide

Provides information about developing applications for Zebra Workstation Connect.

### Compatible cradle / device configurations (Table 1)

| Configuration P/N | Description | Device compatibility |
|---|---|---|
| CRD-EC5X-1SWS-01 | Workstation Docking Cradle Kit with Standard Cup, HDMI, Ethernet, and multiple USB ports. Includes cradle (e.g. CRD-EC5X-1SWS-02), power supply (e.g. PWRBGA12V50W0WW), DC cable (e.g. CBL-DC-388A1-01). Country-specific AC line cords sold separately. | EC50, EC55 |
| CRD-TC2X-1SNWS-01 | TC21/TC26/TC21-HC/TC26-HC Connect Cradle (Workstation): HDMI, Ethernet, USB-A (×4), 3.5 mm headset jack. Includes cradle, PWR-BGA12V50W0WW, CBL-DC-388A2-01. | TC21, TC26, TC21-HC, TC26-HC, TC52, TC52x, TC57, TC57x, TC52ax, TC52x-HC, TC52ax-HC, TC53, TC58 |
| CRD-TC5X-1SWS-01 | Workstation Docking Cradle Kit (Standard Cup, HDMI, Ethernet, multiple USB). Includes cradle (e.g. CRD-TC5X-1SWS1-01), PWRBGA12V50W0WW, CBL-DC-388A1-01. | (TC5X family) |
| CRD-NTC5X-1SNWS-01 | TC53/TC58 Connect Cradle (Workstation): HDMI, Ethernet, USB-A (×4). | TC53, TC58 |
| CRD-NTC7X-1SNWS-01 | TC73/TC78 Connect Cradle (Workstation): HDMI, Ethernet, USB-A (×4). | TC73, TC78 |
| CRD-ET4X-1SNWS-01 | ET40/ET45/ET40-HC/ET45-HC Connect Cradle (Workstation) for 10 / 8 in. tablets: HDMI, Ethernet, USB-A (×4), 3.5 mm headset jack. | ET40, ET45, ET40-HC, ET45-HC |
| CRD-ET5X-1SWS-01 | Workstation Docking Cradle Kit with Standard Cup, HDMI, Ethernet, multiple USB. Includes cradle with Rugged I/O Adaptor (CRD-ET5X-1SCOM2R) or CRD-ET5X-1SCOM1, PWRBGA12V50W0WW, CBL-DC-388A1-01. | ET51, ET56, L10 tablets |
| CRD-L10A-XVEHCOMS21-01 | L10 tablet ships with Lithium-ion battery and power supply. | L10 |

> A Mobility DNA Enterprise (MDNA) license is required to use ZWC on Zebra Professional series devices.

### Revision history (latest entries)

| Revision | Date | Notes | ZWC version |
|---|---|---|---|
| -16 Rev. C | 3/26 | Updated screenshot in Mass Deploying Shortcuts. | 7.1 |
| -16 Rev. B | 2/26 | Removed inaccurate note from Importing Shortcuts. | 7.0 |
| -16 Rev. A | 12/25 | Adjusted wording for continuous Android OS support. | 7.0 |
| -15 Rev. A | 10/25 | Added wireless-connection note in *Configuring the Do Not Change Setting*. | 6.0 |
| -14 Rev. A | 7/25 | Discontinuation notes for Monitor Size and for desktop-shortcut config via Managed Configurations; updated *Configuring Application Behaviors* (v5.1 enhancement). | 5.1 |
| (earlier) | 9/24 | Added Work Profile / COPE support, App Launch Orientation. | 4.1 |
| (earlier) | 6/24 | Lock-task Mode added. | 3.1 |
| (earlier) | 3/24 | Android 13 support. | 3.0 |
| (earlier) | 10/23 | Secure Mass Deployment of configuration files (instead of MC); "Do Not Change" option added. | 2.0 |
| (earlier) | 2/23 | Immersive Mode, Display Settings. | 1.7 |

(Earlier revisions cover Screen Resolution (Inches), Version Control, Always Docked Mode, Paste Shortcuts, licensing updates, scanner support, freeform windows, SIP, application behavior persistence, remote control, screen sharing/EMM lockdown, audio, screen capture, screen dimming, all-apps button, taskbar status access, etc., back to the 1.0 initial release.)

### Supported peripherals

- External touch / non-touch HDMI monitor
- USB-A keyboard / mouse / headsets / headphones
- Zebra USB-A external scanners: DS9308, DS9908, DS8108, DS4608, DS2208, DS2278, DS3678-SR, DS3608-SR, DS9308-SR, MP7000

> Scanning is available on Zebra USB scanners only; scaling is available on 6490 platform devices running Android 11+.
> ET5X tablets: connect headsets via USB-C. USB-A headsets/headphones in the cradle USB-A ports are not supported.

### Service information

Contact Zebra Global Customer Support (`zebra.com/support`). Have ready: serial number, model number / product name, software/firmware type and version.

---

## 2. Zebra DNA Cloud workflow

Before any of the configurations below can be deployed, the organization must have set up Zebra DNA Cloud and enrolled & licensed devices.

The flow seen in the screenshots is a 4-step **Create New App Setup** wizard:

1. **Select App** — choose **Zebra Collection** (App Name: *Workstation Connect*) or **My Collection**, pick an **App Version**, then **Add App**. The **App Details** table shows App Name, Hosting Location, App Version, Developer, Package Name, App Description.
2. **Configure App** — *Would you like to configure the application?* (Yes/No). Opens **Configuration Details** with a *Search Configuration* field and a **Setting Category** list (the managed-configuration tree, see §3).
3. **Name and Description** — `App Setup Name` (auto-generated, editable, e.g. `app_setup_20231025_210927`) and `App Setup Description`.
4. **Review and Apply** — Review summary (App Setup Name/Description, App Details incl. *Hosting Location: Specified Server*, *Package Name: com.zebra.workstatio…*, Configure App: Yes) → **Apply Now** or **Save**.

Apps are uploaded to Zebra DNA Cloud in a **Collection**; the administrator creates an **App Setup Profile** designating an APK plus configuration and data files. Pre-installed apps appear under the **Zebra Collection** tab, organization-installed apps under **My Collection**.

The **My Apps** dashboard tile lists Zebra apps available for setup, including:

- Device Diagnostics Tool (e.g. v2.8.0.18)
- Enterprise Browser (e.g. v3.4.0.25)
- Enterprise Home Screen (e.g. v6.0.9)
- Enterprise Keyboard (e.g. v4.2.0.14)
- **Workstation Connect** (e.g. v1.7.43)
- Device Central (e.g. v4.0.0.12)

(The left navigation shows: Dashboard, New Device Setup, My Devices, Device Settings, **My Apps**, Android Updates, Licensing.)

---

## 3. Managed configurations — full list

The screenshots in the guide show the **Setting Category** list inside the *Configure App → Configuration Details* step. Each entry is a managed configuration that the administrator can enable (the checkbox next to the name) and set. Most controls also expose a top-level **Do not change** value so the administrator can leave the existing on-device setting untouched.

> Setting any configuration to **Do Not Change** persists the previous on-device setting without altering it. If the setting was never configured, the device default persists.

### 3.1 Setting categories (master list, in UI order)

| # | Setting Category | UI sub-fields / option values | Notes |
|---|---|---|---|
| 1 | **Desktop orientation** | *Do not change*, Landscape (no rotation), Portrait (90° left), Landscape inverted (180°), Portrait inverted (270°) | Orientation of the external monitor. Rotation is **not** supported on ET5X. |
| 2 | **Resolution and Size Mode** | *Do not change*, Manual, **Automatic** | *Automatic* picks the preferred resolution & display density from the connected monitor's specs. |
| 3 | **Desktop resolution** | *Do not change*, 1920×1080, 1920×1200, 800×600, 1024×600, 1024×768, 1280×720 | Active when Resolution and Size Mode = Manual. |
| 4 | **Monitor size (deprecated)** | *Do not change*, Large, Default, Small, Smaller, Smallest | Deprecated/discontinued post v5.1. Use *Screen size (inches)*. |
| 5 | **Screen size (inches)** | Free-text numeric (diagonal inches) | Recommended way to calibrate pixel density. |
| 6 | **Desktop UI Elements** (group) | Sub-toggles (each independently configurable): **Shortcuts**, **Wallpaper**, **Launcher Context Menu**, **Notification Panel**, **Taskbar**, **Export managed configurations** | Show / hide UI elements on the desktop. *Export managed configurations* lets users export a config set from the desktop home screen. |
| 7 | **Freeform windows** | *Do not change*, Turn On, Turn Off | When off, apps launch maximized with no window control bar. |
| 8 | **Status icons** (group) | Per-icon visibility toggles: **Battery**, **Bluetooth**, **Cellular**, **Ethernet**, **VPN**, **Wi-Fi**, **SIP**, **Settings UI from icons**, **Audio settings from panel** | Default on the taskbar status area: Battery, Bluetooth, Cellular, Ethernet, VPN, Wi-Fi, SIP, application settings, audio settings. |
| 9 | **Desktop shortcuts** (group) | **Shortcut sorting** (Do not change / by name / by date-added), **Shortcut import file** (full device path, e.g. `/enterprise/usr/zwc/filename.txt`) | Importing a file *replaces* the current set. Accepts paths under `/enterprise/usr` and `/data/tmp/public`; export files are saved to `/enterprise/usr`. Also supports paste-from-clipboard for the shortcut file contents. Configuring shortcuts via package/activity name is **discontinued from v5.1**. |
| 10 | **Wallpaper** (group) | **Wallpaper** (device path & filename of image), **User control** (toggle whether user can change wallpaper) | Max background resolution 4000×2500. The image must already be present on the device when the configuration is processed. |
| 11 | **Application behaviors** (repeating group, click *Add Application behaviors* to add another) | **Package name**, **Activity name** (optional), **On Docking → Action** (Stop / Launch / Move), **On Docking → Window state** (Minimize / Maximize / Restore), **On Undocking → Action** (Stop / Launch / Move), **On Undocking → Window state**, **Device-user Access** (group, see §3.2), **Immersive-mode Taskbar** (auto-hide on/off per package) | Activity name blank → main activity. *Window state* applies to Launch/Move only. Restore + (Move|Launch) honors **App-launch Orientation**; default Portrait. Only one application should be configured to *move* maximized; only one application should be foregrounded on undock. |
| 12 | **Screen Capture** | Allow / Disallow | Permit or restrict capturing the secondary display. |
| 13 | **Desktop SIP** (group) | **Package name**, **Class name** | Sets the preferred SIP shown when docked. Only one SIP can be the default; ZWC saves & restores the previous default on undock. |
| 14 | **Taskbar** (group) | **All Apps Button** (Enable / Disable), **Mobile App Icons** (Show / Hide) | Disabling the All Apps button blocks launching apps from there; users still have shortcuts, notifications, status icons, home screen (unless individually disabled). |
| 15 | **Device behaviors → Screen dimming** | *Do not change*, Turn On, Turn Off | Dims the mobile-device screen on dock; wake by power button. |
| 16 | **Persistence** | *Do not change*, Turn On, Turn Off | When On, ZWC configurations are reapplied automatically after an Enterprise Reset. |
| 17 | **Configuration reset** | *Do not change*, Disable, Enable | Whether the device user can reset all ZWC settings to default. |
| 18 | **Update behavior** | *Do not change*, **On Next Dock**, **Immediately** | When config changes take effect. *Immediately* not available on L10. |
| 19 | **App-launch Orientation** | *Do not change*, Portrait, Landscape | Global default orientation for apps launched on the desktop. Overwrites the system default (Portrait). Does not apply to mobile apps; doesn't apply if the user resizes. Reset by Resolution / Orientation / Density / App-launch-orientation changes. |
| 20 | **Version** | Free-text version string | Identifier the admin attaches to the pushed config. |

### 3.2 Application behaviors → Device-user Access

The screenshot shows a sub-tree under each *Application behaviors* entry. From the prose, *Device-user Access* lets the administrator allow / disallow **per application/activity**:

- Launching from the **Desktop All Apps Panel**
- Launching the application (and specific activities) **from a desktop shortcut**
- Launching all activities **from a notification** in the notification panel
- **Move from mobile to desktop** via the taskbar (all or specific activity)
- **Move from desktop to mobile** via the taskbar (all or specific activity)
- **Visibility of the application's taskbar icon**

> If the use case does not require the user to launch an application on the desktop, set all the above to **Disallow**.

### 3.3 Quick-reference index of *Disable Application behaviors* settings (Table 2)

These are the levers Table 3 of the guide refers to as "Administrator configuration #1…#8":

| # | Disable Application behaviors → … |
|---|---|
| 1 | Taskbar Move to Device |
| 2 | Taskbar Move to Desktop |
| 3 | Taskbar Icon |
| 4 | All Apps |
| 5 | Create Shortcut |
| 6 | Launch Shortcut |
| 7 | Notification |
| 8 | On Undocking → Stop |

### 3.4 Application Settings Strategy (Table 3)

| Category | Description | Recommended admin-config strategy |
|---|---|---|
| A | Apps that run on both primary and secondary screens | Optional configs may help. Use #1 or #3. |
| B | Apps intended only on the secondary monitor | Use #8; block on the primary launcher; use #2 or #3. |
| C | Apps intended on mobile only | Use #4, #5, #6, #7; do not create a default shortcut; do not create a rule to move to secondary on dock. |
| D | Apps that don't run on either screen | Use #3, #4, #5, #6, #7; no default shortcut; block on the primary launcher; no launch rule on dock/undock. |
| E | Apps intended to always run in the background with no user interaction | Use #3, #4, #5, #6, #7; no shortcut; block on the primary launcher; no launch rule on dock/undock. |
| F | Primary launchers that use Lock Task Mode (e.g. AirWatch Launcher) | Use the EMM to allow ZWC and DisplayLink and every app in categories A/B/C; use #3, #4, #5, #6, #7; no shortcut; no rule to move to secondary on dock. |

### 3.5 Kiosk-behavior configuration map

| Administrator configuration | Guideline |
|---|---|
| Edit Desktop UI Elements → Hide Shortcuts | Show/hide shortcuts on the secondary screen |
| Edit Desktop UI Elements → Hide Wallpaper | Show/hide wallpaper on the secondary screen |
| Edit Desktop UI Elements → Hide Launcher Context Menu | Show/hide the right-click context menu |
| Edit Desktop UI Elements → Hide Notification Panel | Show/hide the notification panel |
| Edit Desktop UI Elements → Hide Taskbar | Show/hide the taskbar |
| Disable Freeform Windows | Whether apps run in a movable, resizable window |
| Disable Application behaviors → Taskbar Move to Device | User move desktop→device |
| Disable Application behaviors → Taskbar Move to Desktop | User move device→desktop |
| Disable Application behaviors → Taskbar Icon | Show/hide taskbar icon for the app |
| Disable Application behaviors → All Apps | Whether All Apps panel can launch the app |
| Disable Application behaviors → Create a Shortcut | User can / cannot add a shortcut |
| Disable Application behaviors → Launch Shortcut | User can / cannot launch from a shortcut |
| Disable Application behaviors → Notification | User can / cannot launch from a notification |
| Disable Application behaviors → On Undocking → Stop | User-driven move on undock |
| Taskbar → All Apps Button → Disable | Hide the All Apps button |
| Taskbar → Mobile App Icons → Hide | Hide icons of running mobile apps |

### 3.6 Items configured outside the MC dialog (referenced by the guide)

Some configurations are applied via StageNow, OEMConfig, or the Zebra MX CSPs rather than the *Configure App* dialog above. They affect ZWC behavior and are listed for completeness:

- **Preventing automatic application updates** — `AppMgr` settings, block specific apps from auto-update by package name. (`techdocs.zebra.com/mx/appmgr/`)
- **Keyboard configuration** — keyboard name → layout name mappings via UI Manager / OEMConfig (`uiExternalKeyboardConfig`). Operations: *Add/Replace*, *Remove*, *Remove All*. (`techdocs.zebra.com/mx/uimgr/#external-keyboard-action`)
- **External Keyboard Num-Lock** — UI Manager.
- **External Keyboard Shortcut Action and ID** — UI Manager. Action options: *do not change*, *ignore*, *perform standard handling*, *send to foreground app*. Then assign action to a specific shortcut key.
- **Password Characters Show/Hide** — UI Manager (Security & Location).
- **USB Scanner Configuration** — Datawedge profile; barcode scanners must be in **SSI mode**. (`techdocs.zebra.com/datawedge/11-2/guide/input/barcode/#scannerselection`)
- **Remote Control / Screen Share** — Zebra DNA Cloud 2.7+ via *My Devices → Remote Support*; needs `EventInjectorService` (≥ 4.8.2 for dual-screen) and AccessMgr. OEMConfig display step controls which screen is viewed/controlled. (`techdocs.zebra.com/mx/displaymgr/`, `techdocs.zebra.com/oemconfig/11-2/mc/#steps.step.displayStep`)
- **Audio UI** — `AudioVolUIMgr` CSP for min/max volume; `AudioMgr` for best-path routing. (`techdocs.zebra.com/stagenow/5-4/csp/audiomgr/`, `…/csp/audio/`, OEMConfig audio step.)
- **Generic Intents** — define intents to expose Android actions as shortcuts (admin is responsible for testing the intent).
- **Feedback Channel** — Google Feedback Channel returns `SEVERITY_INFO` (config accepted) or `SEVERITY_ERROR` (config rejected, with details).
- **Editing the configuration's Name and Description** — see step 3 of the wizard above.
- **Lock-task Mode** — admin must add ZWC + DisplayLink (and every package referenced in dock/undock rules) to the AllowList prior to enabling.
- **Secure Mass Deployment of Managed Configurations** — JSON file `workstation_connect_config.txt` placed in `/enterprise/usr` or `/data/tmp/public`; delivered by Storage Secure Manager (SSM) via StageNow `FileMgr` barcode or programmatically. In COPE mode + secure file deployment, enable the **Persistence** flag in OEMConfig.

> Best-path audio routing default order (when the admin doesn't override):
> 1. Cradle/Dock — headset → headphones/speaker (USB unavailable while docked)
> 2. Mobile-device analog (3.5 mm, treated as USB headset) — headset → headphones
> 3. Bluetooth — headset → headphones/speaker
> 4. Monitor (HDMI unavailable while docked) — headphones/speaker (USB or 3.5 mm) → integrated speaker
> 5. Mobile-device headset (unavailable while docked) — integrated mic → integrated speaker
> 6. Mobile-device speakerphone

---

## 4. Operational notes worth carrying forward

- **Display settings** in MC override user-set display settings on every dock. Without an MC display setting, user-set values persist across docks.
- After connecting a new monitor, undock and re-dock to register the new connection.
- Switching between Desktop and Mirror Mode without rebooting depends on ZWC version.
- **COPE mode** (Work Profile for mixed-use company-owned devices) supported only on 6490 and 5430 platforms on Android 13+. While in COPE the following are **not** supported: Reset Configuration, SIP on a secondary display, Persistence over Enterprise Reset, shortcuts to local files, developer interface support.
- **Persist flag**: when set, all previously applied ZWC configurations are reapplied automatically after the app is reinstalled following an Enterprise Reset; when not set, configs are lost on Enterprise Reset.
- "Dock"/"Undock" terms also apply to "connect"/"disconnect" for wireless ZWC.
- For COPE: an Enterprise Reset deactivates licensing — re-activate after reset.
- L10 tablets: see L10 support page; *Immediately* update behavior is not available.
- The device must reboot after the MDNA license is activated.
- When an unsupported feature is used, ZWC shows a dialog stating the feature is unsupported in your version.

---

## 5. Troubleshooting (Table 4)

| Source | Problem | Cause | Solution |
|---|---|---|---|
| Device (workstation cradle with mobile computer or tablet) | External monitor not detected | Device powered off when placed in the cradle and turns on after | Remove device from cradle and re-insert |
| | Display does not change orientation quickly | Time needed for the device to recognize the monitor | Wait for the screen to re-orientate |
| | Peripheral not detected | Device is not detecting the monitor | Remove device from cradle and re-insert |
| | Licensing deactivated | After using ZWC in COPE mode, an Enterprise Reset deactivates licensing | Re-activate licensing after the Enterprise Reset |
| | External monitor blank | Display setting not set properly | **Settings → Display → When the device detects an external monitor**; ensure *Rotate screen orientation* is selected |
| | | Bad cable connection | Remove and re-connect the cable |
| | | Screen capture disabled by default when setting a new Device Owner | Enable screen capture during enrollment |

---

## 6. Quick checklist — every managed configuration that can be set

The user-asked deliverable is the list of managed configurations exposed to the administrator. From the screenshots and prose:

1. Desktop orientation
2. Resolution and Size Mode
3. Desktop resolution
4. Monitor size *(deprecated, post-v5.1)*
5. Screen size (inches)
6. Desktop UI Elements
   - 6a. Shortcuts visibility
   - 6b. Wallpaper visibility
   - 6c. Launcher Context Menu visibility
   - 6d. Notification Panel visibility
   - 6e. Taskbar visibility
   - 6f. Export managed configurations
7. Freeform windows
8. Status icons (per-icon: Battery, Bluetooth, Cellular, Ethernet, VPN, Wi-Fi, SIP, Settings UI from icons, Audio settings from panel)
9. Desktop shortcuts
   - 9a. Shortcut sorting
   - 9b. Shortcut import file path
10. Wallpaper
    - 10a. Wallpaper image path
    - 10b. User control of wallpaper
11. Application behaviors *(repeatable per package)*
    - 11a. Package name
    - 11b. Activity name (optional)
    - 11c. On Docking → Action (Stop / Launch / Move)
    - 11d. On Docking → Window state (Minimize / Maximize / Restore)
    - 11e. On Undocking → Action (Stop / Launch / Move)
    - 11f. On Undocking → Window state
    - 11g. Device-user Access → All Apps
    - 11h. Device-user Access → Create Shortcut
    - 11i. Device-user Access → Launch Shortcut
    - 11j. Device-user Access → Notification
    - 11k. Device-user Access → Taskbar Move to Device
    - 11l. Device-user Access → Taskbar Move to Desktop
    - 11m. Device-user Access → Taskbar Icon visibility
    - 11n. Immersive-mode Taskbar (auto-hide)
12. Screen Capture (Allow / Disallow)
13. Desktop SIP
    - 13a. Package name
    - 13b. Class name
14. Taskbar
    - 14a. All Apps Button (Enable / Disable)
    - 14b. Mobile App Icons (Show / Hide)
15. Device behaviors → Screen dimming
16. Persistence
17. Configuration reset
18. Update behavior (On Next Dock / Immediately)
19. App-launch Orientation (Portrait / Landscape)
20. Version (identifier)

Configurations applied **outside** the per-app MC dialog (still administrator-driven):

- AppMgr — block automatic updates by package
- UI Manager — Keyboard mappings, Num-Lock, Shortcut Action and ID, Password masking
- DataWedge — USB scanner profile (SSI mode)
- DisplayMgr / OEMConfig display step — Remote control screen target
- AudioVolUIMgr / AudioMgr / OEMConfig audio step — Audio min/max and best-path routing
- Generic Intents (intent shortcut definitions)
- Lock-task Mode AllowList (must include ZWC, DisplayLink, and any docking-rule packages)
- Secure Mass Deployment via SSM (`workstation_connect_config.txt` in `/enterprise/usr` or `/data/tmp/public`)
- Google Feedback Channel (read-back of MC results: `SEVERITY_INFO` / `SEVERITY_ERROR`)

---

## 7. Source page map

| Pages | Section |
|---|---|
| 1 | Cover (MN-004291-16EN Rev. C) |
| 2 | Copyright / Terms of Use |
| 3–4 | Contents |
| 5–13 | About This Guide (configurations, revision history, peripherals, conventions, service info) |
| 14–49 | Zebra DNA Cloud (managed configurations, system configurations, kiosk, licensing, deployment, Lock-task) |
| 50 | Troubleshooting (Table 4) |
| 51 | `www.zebra.com` back cover |

