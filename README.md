# EcarPlay

**EcarPlay** brings native wired and wireless Apple CarPlay directly to compatible Android automotive head units — built with first-class integration for **Proton X50 / Geely ECARX E01** and Android 5.0+ (API 21+) infotainment systems. Connect a standard iPhone with no external USB CarPlay dongle, Mac, or jailbreak required.

![EcarPlay Home Screen](screenshots/02-home-ready.png)

## Highlights

- **Wireless & USB CarPlay** — Connect wirelessly over the vehicle's built-in Wi-Fi hotspot with automated Bluetooth iAP2 handover on supported E01 / Goodocom head units, or plug in directly over USB (with QdLink USB takeover guard and head-unit wake resume).
- **Proton X50 Steering Keys & Instrument Cluster Integration** — Control CarPlay media skip, Siri, and phone calls directly from the steering wheel, and project turn-by-turn arrows, lane guidance, road names, distance, ETA, and now-playing music info onto the digital instrument cluster (DIM).
- **Tailored for Automotive Displays** — Adaptive layout for `1920×720` ultrawide and standard head-unit screens, automatic vehicle day/night switching, system-bar hiding, and independent media/navigation audio routing.
- **Signed In-App Updates** — Check, verify, and install signed EcarPlay releases directly from **Settings → About → Check for updates** (including `/system/app` self-updating on E01 units).

## Download (`v0.1.08`)

| File | Version | Package | Min Android | SHA-256 |
| --- | --- | --- | --- | --- |
| [EcarPlay-0.1.08.apk](EcarPlay-0.1.08.apk) | `0.1.08` (`versionCode = 9`) | `com.shihab.diplay` | Android 5.0+ (API 21) | `5f5a1cde4a903b660fadcfa7434d215996a00c74faad66eeec2c239166528bb9` |

## Quick Start

1. **Prerequisites** — Make sure your X50 IHU is [running on ATLAS firmware 617/618](https://github.com/xeon1989/Proton-X50-IHU-Upgrade-Downgrade).
2. **Install on the head unit** — Install `EcarPlay-0.1.08.apk` on the vehicle's Android head unit (do not install on your iPhone). See [here](https://github.com/xeon1989/Proton-X50-APK-Installer-ATLAS/blob/main/Install_Your_Own_Apps.md) on how to sideload.
3. **Activate your vehicle** — Power on the vehicle so the head unit can read its VIN, enter your registered email address, and tap **Request license**.
4. **Connect your iPhone**:
   - **Wireless:** Hotspot is activated automatically on app launch, pair or select your iPhone in **Choose iPhone**, and tap **Connect wireless**.
   - **Wired:** Plug your iPhone into the car's data USB port and tap **Connect USB**.

## Screenshots

### On the road

https://github.com/user-attachments/assets/86b9bb8e-a494-407b-b18c-a25e0540289c

CarPlay on a Proton X50 head unit — maps, music, and the home screen.

### License Activation (VIN-Bound)
![Activate EcarPlay](screenshots/01-activate-license.png)

### Driver-Goal Settings Overview
![Settings Overview](screenshots/03-settings-overview.png)

### Display & Day/Night Controls
![Display Settings](screenshots/05-settings-display.png)

### Instrument Cluster Guidance & Music (Proton X50)
![Vehicle & Instrument Cluster Settings](screenshots/06-settings-vehicle-cluster.png)

### About & Active Offline License
![About EcarPlay](screenshots/04-settings-about-license.png)

---

*EcarPlay is an independent project based on `xcertplay` (GPL-3.0) and is not affiliated with or certified by Apple Inc., PROTON, Geely, or BYD. Apple CarPlay is a trademark of Apple Inc.*
