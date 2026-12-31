# Wisper-نياپو v2.0.0 — Standalone Browser-Free Offline Android APK

This folder is a **100% native Android app (v2.0.0)** with **ZERO `INTERNET` permission** and **NO WebView / browser / GitHub ZIP screen inside the app**.
Every feature runs natively on-device over Bluetooth LE & Wi-Fi Direct:
- **Wisper window** with **General / Family / Private** buttons on the title bar + **Cam / Photo / Mic** right alongside the message box
- **5-second auto-dismiss popup preview** whenever a new peer or public wisper arrives
- **Auto-Reply** option covering General, Family, and Private normal messages (skips SOS/urgent/media)
- **Colorful top-bar Profile/ID card** with **Edit & Save Name** anytime (zero name inside SOS button)
- **Clean Nearby peer cards** showing peer **Name**, **Code**, and **Pin** (add to Family / quick Private Wisper)
- Group & private encrypted text chat (**ECDH P-256** key exchange on connect + optional **Family/Group PIN**)
- **Ultra-light compressed photos** (~30–60 KB JPEG, Nearby only) & **push-to-talk voice notes** (`VOC1|`, AAC/M4A ≤ 12s, Nearby only)
- **Avoid (temporary appear-offline)** per peer (24h auto-expiry, reversible via **Show Again**; SOS always passes through)
- **SOS broadcast** with one-tap crisis presets (*Medical*, *Flood/Fire*, *Need Water*, *I Am Safe*), battery %, optional GPS, **live "Heard by X" receipts**, and dedicated **HIGH-priority alarm notification channel**
- **Hardware Torch SOS Morse strobe** (photosensitivity confirm + max brightness / wake-lock screen strobe fallback) + **native AudioTrack SOS Siren**
- **Offline First-Aid card**, saved **family contacts / blood group / meeting point**
- **3-unique-user Threat (Bin) auto-block** persisted for 7 days across app restarts (repeat reports from 1 user mute locally only)
- **English / اردو / سنڌي** language switcher + Battery Survival throttling

## Option 1 — Free GitHub Cloud APK Build (No PC needed)
1. **Before uploading a new build**, replace all files in your GitHub repo with the unzipped contents of this package (including `.github/workflows/build-apk.yml` at the repo root).
2. Open the **Actions** tab — GitHub builds `Wisper-Offline-Mesh.apk` (**v2.0.0**) + `Wisper-Offline-Mesh.apk.sha256` automatically.
3. **Important:** Uninstall any older Wisper / SynpNet APK (or old WebView APK) from your phone before installing a new debug APK.
4. Optional **Signed Release APK**: add these repository secrets under *Settings → Secrets and variables → Actions*:
   - `KEYSTORE_BASE64` (base64 of your `.jks` keystore)
   - `KEYSTORE_PASSWORD`
   - `KEY_ALIAS`
   - `KEY_PASSWORD`
   (If omitted, the workflow safely builds a test debug APK.)
5. Verify integrity before sharing in your community:
   ```bash
   sha256sum -c Wisper-Offline-Mesh.apk.sha256
   ```

## Option 2 — Build Locally in Android Studio
1. Open **Android Studio → Open** and pick this unzipped folder.
2. Wait for **Gradle Sync**, then run **Build → Build APK(s)**.

## 3-Phone Flight Mode Multi-Hop Test Checklist
1. Install the APK on **Phones A, B, and C**.
2. Turn **ON Flight Mode** on all 3 phones; then turn **ON Bluetooth + Wi-Fi + Location** (no router or SIM).
3. Grant Nearby Devices, Notifications, Camera/Mic (optional for torch/photos/voice notes), and Battery **Unrestricted**.
4. Connect **A ↔ B** and **B ↔ C** (move A and C out of direct range).
5. Send **SOS** from **A** -> verify **C** triggers the high-priority SOS alarm with battery % + GPS, taps **I Heard / Coming**, and **A** sees **"Heard by 1"**.
6. Send a compressed photo or short voice note from **A**, and test **Avoid** to appear offline to one peer while staying visible to the other.

## Universal Middle-Man Connector & Phone Compatibility Matrix
| Phone Type | How Wisper-نياپو Connects It | Internet / SIM Needed? |
|---|---|---|
| **Android 8+ (BT5 Long Range)** | Nearby Connections + **Dual BLE (Coded PHY + Legacy)** + BT Classic RFCOMM | No |
| **Older Android 8+ (BT4.x)** | Nearby Connections + **Legacy BLE** + BT Classic RFCOMM | No |
| **Huawei / De-Googled / Budget scan-only** | **Classic Bluetooth RFCOMM bridge** (pair once in BT settings) + BLE scan | No |
| **iPhone / iPad / KaiOS / Laptops** | *Optional* Local-Only Hotspot Web Portal (see note below) | No SIM/Internet |
| **Non-smart keypad phones (no browser)** | Not app-compatible — use SOS torch/siren or carrier SMS when up | — |

### Optional Note for iPhone & Browser-Only Phones
Android OS requires declaring `android.permission.INTERNET` to open **any** local TCP/HTTP socket (even a strictly offline `LocalOnlyHotspot` with zero external internet). This blueprint intentionally keeps **ZERO `INTERNET` permission** by default for maximum privacy on Android-to-Android blackout meshes. If you later want a dedicated bridge phone to also host a local browser page for iPhones, add a separate build flavor with `LocalOnlyHotspot` + local HTTP chat bound strictly to the hotspot interface.

## De-Googled / Huawei Phones (No Google Play Services)
Google Nearby Connections requires Google Play Services. On GMS-free phones, **Wisper-نياپو** automatically runs its **Middle-Man Connector** in **Dual BLE + Classic BT RFCOMM mode** for text messages, SOS alerts, receipts, and threat reports.
