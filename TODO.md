# KIT — Project Rebuild TODO

Original hackathon project: mesh-based SOS broadcasting over Google Nearby Connections (P2P_CLUSTER),
tested across two ends of a hospital building with 3 phones and no SIM.

---

## Current State Assessment

| Item | Status |
|---|---|
| Plugin version | `1.0.3` — **3 major versions behind** (current: `4.0.1`) |
| Dart SDK constraint | `>=2.1.0 <3.0.0` — **incompatible with any Flutter since May 2023** |
| Android `compileSdkVersion` | `28` — current is `35` |
| `play-services-nearby` | `16.0.0` — current is `19.x` |
| iOS implementation | Stub only — was never implemented |
| Android 12+ permissions | Missing `BLUETOOTH_SCAN`, `BLUETOOTH_ADVERTISE`, `BLUETOOTH_CONNECT` |
| UI widgets | Uses removed `RaisedButton` — replace with `ElevatedButton` |
| Google Nearby Connections API | ✅ Active, not deprecated |
| Nearby **Messages** API | ❌ Deprecated Dec 2023 — unrelated, not used here |

---

## How to Run Locally (Minimum Fixes Required)

### 1. Update Dart SDK constraints

**`pubspec.yaml` (plugin root):**
```yaml
environment:
  sdk: ">=3.0.0 <4.0.0"
```

**`example/pubspec.yaml`:**
```yaml
environment:
  sdk: ">=3.0.0 <4.0.0"
dependencies:
  cupertino_icons: ^1.0.6
  image_picker: ^1.0.0
```

### 2. Update Android build config

**`android/build.gradle`:**
```groovy
compileSdkVersion 35
dependencies {
    api 'com.google.android.gms:play-services-nearby:19.1.0'
}
```

### 3. Add Android 12+ Bluetooth permissions

**`android/src/main/AndroidManifest.xml`:**
```xml
<uses-permission android:name="android.permission.BLUETOOTH_SCAN"
    android:usesPermissionFlags="neverForLocation" />
<uses-permission android:name="android.permission.BLUETOOTH_ADVERTISE" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
```

### 4. Fix deprecated widgets in example app

Replace all `RaisedButton(...)` → `ElevatedButton(...)` in `example/lib/main.dart`.

### 5. Run
```bash
cd example
flutter pub get
flutter run
```

> **Realistic recommendation**: Skip patching 1.0.3 and start a fresh Flutter project
> using `nearby_connections: ^4.0.1` — the API surface is the same but all the above
> issues are already resolved upstream.

---

## Rebuild Architecture

### Design Goals
- Cross-platform: Android + iOS in the same mesh
- No internet / no SIM required
- Resilient: no single point of failure
- Low battery usage on most nodes
- Text/SOS messages as primary payload; large payloads secondary

---

### Chosen Architecture: BLE-Primary Mesh + WiFi Direct Bridge

**Why BLE as primary:**
- All devices (Android + iOS) support BLE **dual-role** simultaneously:
  both advertising (peripheral) and scanning/connected (central)
- No AP/STA exclusivity — every device is a full mesh node at once
- Cross-platform: same BLE GATT protocol speaks between Android and iOS
- Power draw: ~15–30 mW active vs ~300–500 mW for WiFi hotspot

**Why WiFi as secondary bridge only:**
- WiFi Direct range: ~150–200m vs ~30m for BLE — useful for bridging clusters
- Only elected bridge nodes activate WiFi (Android only — iOS has no programmatic hotspot API)
- Bridges link distant BLE clusters without requiring all devices to burn WiFi power

```
BLE Cluster 1                              BLE Cluster 2

[iPhone]──┐                                   ┌──[iPhone]
[Android]─┤──BLE mesh──[Android]──WiFi Direct──[Android]──BLE mesh─┤
[iPhone]──┘             (bridge)               (bridge)             └──[Android]

        ~30m per BLE hop              ~150–200m WiFi
```

**iPhones** are BLE-only nodes (full mesh participants, cannot programmatically create hotspots).  
**Android devices** can additionally be elected as WiFi Direct bridge nodes.

---

### Message Layer Protocol (Platform-Agnostic Dart)

Every message carries:
- `uuid` — unique message ID (for deduplication)
- `ttl` — time-to-live hop counter (decremented at each relay, dropped at 0)
- `type` — SOS / INFO / RESOURCE / ACK
- `payload` — message body
- `originId` — originating device ID
- `timestamp` — unix ms

Each node relays a received message to all connected peers **except** the sender,
only if `uuid` not in seen-cache and `ttl > 0`.

Large payloads (images etc.) are flagged to route via WiFi bridge only.

---

### Layer Stack

```
┌────────────────────────────────────────────────────────┐
│              App UI (Flutter)                          │
├────────────────────────────────────────────────────────┤
│         Message Layer (Dart)                           │
│  - TTL decrement + deduplication cache                 │
│  - Routing: BLE for small msgs, WiFi bridge for large  │
│  - Bridge election logic (battery > 50%, Android only) │
├──────────────────────┬─────────────────────────────────┤
│   BLE Transport      │   WiFi Bridge Transport         │
│   (all devices)      │   (Android bridge nodes only)   │
│   flutter_blue_plus  │   nearby_connections ^4.0.1     │
│   + ble_peripheral   │   Strategy: P2P_POINT_TO_POINT  │
└──────────────────────┴─────────────────────────────────┘
```

---

## Required Libraries

### Core Transport

| Package | Platform | Purpose | Link |
|---|---|---|---|
| `flutter_blue_plus` | Android + iOS | BLE central role (scanning, connecting, GATT) | https://pub.dev/packages/flutter_blue_plus |
| `flutter_ble_peripheral` | Android + iOS | BLE peripheral role (advertising, accepting) | https://pub.dev/packages/flutter_ble_peripheral |
| `nearby_connections ^4.0.1` | Android only | WiFi Direct bridge between BLE clusters | https://pub.dev/packages/nearby_connections |

### Alternative: All-in-One Cross-Platform (if avoiding raw BLE complexity)

| Package | Platform | Notes | Link |
|---|---|---|---|
| `flutter_nearby_connections_plus` | Android + iOS | Unified API: Nearby Connections on Android, MultipeerConnectivity on iOS. Android↔iOS mesh not possible (different protocols), but useful for same-OS clusters | https://pub.dev/packages/flutter_nearby_connections_plus |
| Bridgefy SDK | Android + iOS | Commercial. True cross-platform BLE mesh out of the box. Requires API key. Had security issues in 2020 (rebuilt). | https://bridgefy.me / https://pub.dev/packages/bridgefy |

### Supporting

| Package | Purpose | Link |
|---|---|---|
| `battery_plus` | Bridge election: check battery level before activating WiFi | https://pub.dev/packages/battery_plus |
| `connectivity_plus` | Monitor transport availability | https://pub.dev/packages/connectivity_plus |
| `uuid` | Generate message UUIDs | https://pub.dev/packages/uuid |

---

## Known Cross-Platform Limitations

| Scenario | Works? | Notes |
|---|---|---|
| Android ↔ Android (BLE) | ✅ | |
| iOS ↔ iOS (BLE) | ✅ | Background: needs `bluetooth-peripheral` UIBackgroundMode |
| Android ↔ iOS (BLE) | ✅ | Common GATT protocol — this is the whole point |
| Android ↔ Android (WiFi Direct bridge) | ✅ | High bandwidth, ~150–200m |
| iOS as WiFi bridge | ❌ | No programmatic hotspot API on iOS |
| iOS in background | ⚠️ | Connections drop unless `bluetooth-peripheral` entitlement granted |
| Android in background | ✅ | Run as foreground service with persistent notification |

---

## Existing Apps in This Space (Reference)

| App | Tech | Notes |
|---|---|---|
| **Bridgefy** | BLE mesh (proprietary) | Commercial, millions of downloads, used in Myanmar coup / Ukraine blackouts. Had security vulnerabilities (2020). |
| **Briar** | BLE + WiFi Direct + Tor | Open source, Android only, privacy-focused, used by journalists/activists |
| **goTenna Mesh** | LoRa radio + BLE to phone | Hardware dongle required. ~6km per hop. Used by FEMA, Red Cross. |
| **Meshtastic** | LoRa + BLE | Open source, large hobbyist community. Flutter-based app. |
| **SOSBlue** | BLE + WiFi Direct | Open source, no data collection, message ACK |
| **DisasterMesh** | Rust, BLE + WiFi Direct | Ed25519 + AES-GCM encrypted, store-and-forward routing |

---

## Feature Ideas (To Prioritise)

- [ ] SOS broadcast with GPS coordinates (offline maps via `flutter_map` + OpenStreetMap tiles)
- [ ] Message signing (Ed25519) so broadcasts can't be spoofed
- [ ] Store-and-forward: persist messages so latecomers see prior broadcasts
- [ ] Hop-count display in UI (shows how many hops away a message originated)
- [ ] Bridge node UI indicator + manual bridge toggle
- [ ] Battery-aware bridge election (auto-demote if battery < 20%)
- [ ] Large payload (photo) routing exclusively via WiFi bridge
- [ ] Message TTL configuration per message type (SOS = high TTL, chat = low TTL)
- [ ] iOS background mode via silent audio session trick (workaround for backgrounding)
