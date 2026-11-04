# Hopcast Android SDK

Hopcast adds **peer-assisted content delivery** to your Android app: nearby phones exchange
your app's content directly, device-to-device, instead of re-downloading it from your
servers. Two complementary flows are available:

- **Offline mode**: manual, AirDrop-like, and works **without any internet connection**.
  Your app drives discovery, connection and sending through the SDK and gets callbacks for
  every step. Since 0.6.0 it runs over **Bluetooth LE + Wi-Fi**, chosen automatically, and
  reaches **iPhones** running HopcastKit 0.6.0.
- **Online mode**: fully automatic. Your app tells Hopcast which contents each device
  *has* and which contents it *needs*; the Hopcast cloud matches nearby devices and the
  SDK performs the transfer in the background. No transfer UI to build.

Both flows share one device identity, one cache directory and one set of listeners, and
can run side by side (`HYBRID` mode). Every exchange is reported to your Hopcast
dashboard, including whether it used the online or offline flow.

## What's new in 0.6.0

Released 2026-11-04. Full notes: [CHANGELOG.md](CHANGELOG.md#060--2026-11-04).

- **No transport to choose.** One automatic mode, Bluetooth LE + Wi-Fi: Bluetooth LE for
  discovery, messages and small files; Wi-Fi Direct (Wi-Fi Aware as fallback) for large
  files between Android phones, negotiated over Bluetooth with no system dialog.
- **Android ↔ iPhone**: discovery, messages (`sendBytes`) and files up to the Bluetooth
  cap with iPhones running HopcastKit 0.6.0.
- **Background and Doze** with a `connectedDevice` foreground service (the SDK's
  `HopcastService` or your own). No wakelock.
- **Requirements are enforced, never silently degraded**: `build()` checks the API level,
  the merged manifest and the foreground service, and reports each missing item in
  `HopcastSDK.integrationError` (or throws it from `Builder.buildOrThrow()`).
  `HopcastSDK.getMissingPermissions()` lists the runtime permissions still to request.
- **The SDK proposes, the app decides**: `peerInfo(endpointId)` tells you, per neighbor,
  the platform, the links, the largest file sendable now (`maxFileBytes`) and whether a
  larger file will wait for Wi-Fi (`canUpgradeToWifi`); `trySendFiles` returns a typed
  `SendFilesResult` with a `SendRefusalReason`.
- **"Too large for Bluetooth" is always explicit**: refused up front, or reported as
  `TransferFailed(TOO_LARGE_FOR_BLUETOOTH)`; never a silent stall.
- **Bluetooth wake-up for large payloads**: `PendingPayloadListener` tells the receiver a
  large payload waits for Wi-Fi, and the sender that its send is waiting.
- Bluetooth LE reliability fix: a file no longer stays at 100 % then fails after 10 s
  while the receiver gets it later.
- No public declaration of 0.5.2 was removed or changed. **A 0.6.0 phone does not see a
  0.5.2 phone**: read [Migrating from 0.5.2](#212-migrating-from-052).

**This repository contains:**

| Path | Content |
|---|---|
| `maven/` | A static Maven repository holding the SDK (`fr.hopcast:sdk-hopcast-android`): compiled AAR, POM, Gradle module metadata, checksums |
| `docs/API.md` | Public API reference (Android and iOS side by side) |
| `CHANGELOG.md` | Release notes |

Requirements: devices on **Android 8.0 (API 26)** or later (the library itself declares
`minSdk 21`; set your app's `minSdk` to 26), compileSdk 34 recommended. Wi-Fi transfers
between Android phones need API 29+.

Looking for iOS? See [Hopcast/hopcast-sdk-ios](https://github.com/Hopcast/hopcast-sdk-ios).

---

## 1. Installation

The SDK is served straight from this repository: no account or credentials needed.

### 1.1 Declare the repository

**`settings.gradle.kts`** (Kotlin DSL, recommended):

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://raw.githubusercontent.com/Hopcast/hopcast-sdk-android/main/maven")
    }
}
```

**`settings.gradle`** (Groovy DSL):

```groovy
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://raw.githubusercontent.com/Hopcast/hopcast-sdk-android/main/maven' }
    }
}
```

**Legacy projects** that still declare repositories in the root `build.gradle`:

```groovy
allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://raw.githubusercontent.com/Hopcast/hopcast-sdk-android/main/maven' }
    }
}
```

### 1.2 Add the dependency

**`app/build.gradle.kts`**:

```kotlin
android {
    defaultConfig {
        minSdk = 26   // the SDK refuses to start below API 26 (see section 2.1)
    }
    compileOptions {
        // Required: the SDK uses java.time / CompletableFuture back-ported by desugaring.
        isCoreLibraryDesugaringEnabled = true
        sourceCompatibility = JavaVersion.VERSION_1_8
        targetCompatibility = JavaVersion.VERSION_1_8
    }
    packaging {
        resources {
            // Duplicate metadata files shipped by the MQTT client's transitive dependencies.
            excludes += setOf(
                "META-INF/INDEX.LIST", "META-INF/io.netty.versions.properties",
                "META-INF/DEPENDENCIES", "META-INF/LICENSE", "META-INF/LICENSE.txt",
                "META-INF/NOTICE", "META-INF/NOTICE.txt",
            )
            pickFirsts += setOf("META-INF/native-image/**")
        }
    }
}

dependencies {
    implementation("fr.hopcast:sdk-hopcast-android:0.6.0")
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.0.4")

    // Online / hybrid mode only — see the note below.
    implementation("com.google.firebase:firebase-messaging:23.4.1")
}
```

**`app/build.gradle`** (Groovy):

```groovy
android {
    defaultConfig {
        minSdk 26
    }
    compileOptions {
        coreLibraryDesugaringEnabled true
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    packaging {
        resources {
            excludes += ['META-INF/INDEX.LIST', 'META-INF/io.netty.versions.properties',
                         'META-INF/DEPENDENCIES', 'META-INF/LICENSE', 'META-INF/LICENSE.txt',
                         'META-INF/NOTICE', 'META-INF/NOTICE.txt']
            pickFirsts += ['META-INF/native-image/**']
        }
    }
}

dependencies {
    implementation 'fr.hopcast:sdk-hopcast-android:0.6.0'
    coreLibraryDesugaring 'com.android.tools:desugar_jdk_libs:2.0.4'

    // Online / hybrid mode only — see the note below.
    implementation 'com.google.firebase:firebase-messaging:23.4.1'
}
```

Notes:

- **Core library desugaring is mandatory**: without it the build stops with
  *"Dependency 'fr.hopcast:sdk-hopcast-android:…' requires core library desugaring to
  be enabled"*.
- **Firebase Cloud Messaging is not pulled in by the SDK.** It is only used by the online
  mode, as a wake-up channel when Android has suspended your app. Offline-only apps don't
  need it. Apps using `ONLINE_ONLY` or `HYBRID` add `com.google.firebase:firebase-messaging`
  themselves (plus the usual `google-services` plugin and `google-services.json`). Without
  it the online mode still works whenever your app is running — it just can't be woken up.
- **R8 / ProGuard**: see [section 1.3](#13-r8--proguard-minified-release-builds).

### 1.3 R8 / ProGuard (minified release builds)

The AAR ships consumer rules that R8 applies to your app automatically, with R8 **full
mode** (the AGP 8+ default):

- the SDK's public API, its manifest-referenced services and its listener interfaces;
- the MQTT client stack (HiveMQ, Netty, JCTools), which resolves some members by name at
  runtime — its members are kept, unused classes are still removed;
- the `-dontwarn` entries for optional classes those libraries reference (OkHttp's
  Conscrypt / BouncyCastle / OpenJSSE TLS providers, Netty's compression codecs, logging
  back-ends…), so a minified build does not stop on *"Missing class …"*.

The device-to-device wire protocol does not depend on reflection, so it cannot be altered
by your R8 configuration: a debug (unminified) build and a release (minified) build of
your app exchange files with each other normally.

What this does **not** cover: rules your own code needs, and keep rules for dependencies
you add yourself (e.g. `firebase-messaging`, which ships its own). If you write custom
rules, don't `-dontshrink` / `-keep` the whole SDK — it is not necessary.

To verify a release build, call `HopcastSDK.runProtocolSelfCheck()` (no build or
provisioning needed): `passed` must be `true`, and the `fingerprint` must be identical in
your debug and release variants.

The published AAR is itself shrunk by R8, with every SDK log call removed.

All SDK entry points live on the `fr.hopcast.sdk.HopcastSDK` object.

---

## Getting your SDK key

Your SDK key (`pk_live_…`) is obtained from your Hopcast account management console at
**https://console.hopcast.io**. It is designed to be embedded in your app and can be
revoked at any time from the console.

---

## 2. Integration guide

### 2.1 Requirements checked by the SDK

The SDK imposes its requirements and never degrades silently. `Builder.build()` checks
them; if one is missing it records a `HopcastIntegrationException` in
`HopcastSDK.integrationError` (its `missing` list names every item) and **does not start**
the device-to-device engine (nor the online subsystem): discovery, connections and sends
no-op, `trySendFiles` returns `Refused(NOT_READY)`, `sendFiles` returns `null`.
Provisioning keeps working. `Builder.buildOrThrow()` throws the same exception instead.

| # | Requirement | Missing → `IntegrationRequirement` |
|---|---|---|
| 1 | Device on **API level 26+** (Android 8.0). Set your app's `minSdk` to 26 to exclude older devices from the store | `MinApiLevel(required = 26, actual)` |
| 2 | The SDK's manifest permissions, merged automatically (don't remove them with `tools:node="remove"`): `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_STATE`, `CHANGE_NETWORK_STATE`; `BLUETOOTH` + `BLUETOOTH_ADMIN` (API ≤ 30) or `BLUETOOTH_SCAN` + `BLUETOOTH_CONNECT` + `BLUETOOTH_ADVERTISE` (API 31+); `ACCESS_FINE_LOCATION` (API ≤ 32, + `ACCESS_COARSE_LOCATION` on 31–32); `NEARBY_WIFI_DEVICES` (API 33+); `FOREGROUND_SERVICE` (API 28+); `FOREGROUND_SERVICE_CONNECTED_DEVICE` (API 34+) | `ManifestPermission("android.permission.…")` |
| 3 | A **foreground service of type `connectedDevice`** declared by the app: the SDK's `HopcastService` ([section 2.2](#22-manifest-runtime-permissions-and-foreground-service)) or your own service with `android:foregroundServiceType="connectedDevice"` (checked on API 29+) | `ForegroundService("fr.hopcast.sdk.service.HopcastService", "connectedDevice")` |

These are build or manifest problems, never user choices: fail loudly in development.

```kotlin
try {
    HopcastSDK.Builder("Alice", context, null, File(context.cacheDir, "hopcast")).buildOrThrow()
} catch (e: HopcastIntegrationException) {
    error("Hopcast integration incomplete: ${e.missing}")
}
```

Runtime permissions the **user** has not granted yet are not misconfigurations: the engine
starts, but Bluetooth and Wi-Fi stay silent until you request them (next section).

### 2.2 Manifest, runtime permissions and foreground service

The SDK manifest is merged into your app: it declares every permission of section 2.1 plus
`POST_NOTIFICATIONS`, and optional `uses-feature` entries (`bluetooth_le`, `wifi.direct`,
`wifi.aware`, all `required="false"`).

**Runtime permissions.** `HopcastSDK.getRequiredPermissions()` adapts to the API level;
`HopcastSDK.getMissingPermissions()` returns those still to request (empty = all granted).
Request them with `ActivityCompat.requestPermissions` **before** `startSharing()`:

| API level | Dangerous permissions returned | User-facing group |
|---|---|---|
| 31+ (Android 12+) | `BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`, `BLUETOOTH_ADVERTISE` | "Nearby devices" |
| 33+ (Android 13+) | `NEARBY_WIFI_DEVICES` (Wi-Fi Direct / Aware) | "Nearby devices" |
| 29+ | `ACCESS_FINE_LOCATION` (+ `ACCESS_COARSE_LOCATION` on 31–32), for BLE scan and Wi-Fi Direct | "Location" |
| 26–28 | `ACCESS_COARSE_LOCATION` | "Location" |

The lists also contain normal permissions (`INTERNET`, Wi-Fi state…), which are granted at
install time and never reported as missing. `POST_NOTIFICATIONS` (API 33+) is not in these
lists: request it yourself if you want the foreground-service notification to be shown.

**Foreground service** (requirement 3). The SDK needs a live process to keep Bluetooth
links, scanning and advertising running in the background and in Doze. Declare the SDK's
service, or give your own foreground service the `connectedDevice` type:

```xml
<service
    android:name="fr.hopcast.sdk.service.HopcastService"
    android:exported="false"
    android:foregroundServiceType="connectedDevice" />
```

Start it from a **visible** activity, after the Bluetooth permissions are granted
(Android 14+ refuses `startForeground(connectedDevice)` otherwise, and forbids starting it
from the background), with the action `ServiceActions.INIT`. Customise the notification
through `NotificationParameters` (`notificationTitle`, `notificationText`, `smallIconRes`)
before starting it. Apps targeting API 34+ declare the `connectedDevice` foreground service
use in the Play Console.

`HopcastService` also accepts `ServiceActions.ENABLE_OFFLINE`, `DISABLE_OFFLINE`,
`ENABLE_ONLINE` and `DISABLE_ONLINE` to toggle the matching mode. It stops itself when the
user swipes the task away.

### 2.3 Build the SDK at every launch

Build the SDK **once per process, at every launch** (typically from `Application.onCreate`
or the component that starts first), before using any other API and before registering
listeners. Calling `build()` again returns the existing instance; configuration changes
after the first `build()` are ignored (after an integration error, `build()` checks again).

```kotlin
HopcastSDK.Builder(
    deviceId = "Alice's Pixel",                       // human-readable name shown to neighbors
    context = applicationContext,
    lifecycleOwner = null,                            // manage the lifetime with release()
    cacheDirectory = File(filesDir, "hopcast")        // where received files land
)
    .setMode(Mode.OFFLINE_ONLY)                       // OFFLINE_ONLY | ONLINE_ONLY | HYBRID
    .setServiceId("hopcast")                          // devices only see peers with the same id
    .setAutoAcceptConnections(false)                  // offline flow: ask the user first
    .setIncomingTransferPolicy(IncomingTransferPolicy.MANUAL)
    // .setBluetoothMaxFileBytes(256 * 1024)          // Bluetooth file cap, 0…2 MiB (default 256 KiB)
    // .setOnlineConfig(OnlineConfig())               // required for ONLINE_ONLY / HYBRID
    .build()

HopcastSDK.integrationError?.let { /* see section 2.1 */ }
```

Notes:

- `cacheDirectory` is both where received files are written and where the online mode
  looks up files by content id when this device serves content. **The file name is the
  content id.**
- `Mode` decides which flows your app can activate at runtime; `HYBRID` allows both.
- `serviceId` defaults to your package name. Use the **same value in your Android and iOS
  apps** so they can discover each other.
- Auto-accept only affects the *manual* offline flow. Online-mode transfers are always
  automatic.
- There is no transport option: the SDK chooses the links (section 2.7).

### 2.4 Enroll the device (once)

Call `provision` after your user's first sign-in, while the device is online. This is a
one-time operation: the resulting device identity is stored encrypted (Android Keystore)
and survives app restarts and offline periods.

```kotlin
HopcastSDK.provision(sdkKey = "pk_live_…", userId = user.id) { result ->
    result.onSuccess { /* The device is enrolled; the SDK is now operational. */ }
          .onFailure { /* Show a retry path — the SDK stays inert until provisioning succeeds. */ }
}
```

This overload requires `build()` to have run. To enroll before building the SDK (e.g.
right after login), use the overload taking a `Context`:
`HopcastSDK.provision(context, sdkKey, userId) { … }`. In `ONLINE_ONLY` / `HYBRID`, the
name a phone announces over Bluetooth is fixed when the SDK is built, so prefer
provisioning **before** `build()` with this overload.

**The SDK is inert until provisioned**: every other API safely no-ops (`trySendFiles`
returns `Refused(NOT_READY)`). Check `HopcastSDK.isProvisioned` to decide whether to call
`provision` again (calling it when already provisioned succeeds immediately, without any
network call). Failures are `HopcastIdentityException.Server` (HTTP error, `statusCode`),
`HopcastIdentityException.InvalidResponse` or an `IOException` (network).

`HopcastSDK.clearIdentity()` drops the identity (account switching, tests); re-provision
afterwards.

### 2.5 Register listeners

```kotlin
HopcastSDK.setDeviceDiscoveryListener(discoveryListener)
HopcastSDK.setConnectionListener(connectionListener, tag = "app")
HopcastSDK.setTransferListener(transferListener, tag = "app")
HopcastSDK.setPendingPayloadListener(pendingPayloadListener, tag = "app")
HopcastSDK.setPeerLinksListener(peerLinksListener, tag = "app")
HopcastSDK.setOnAppBytesReceivedListener(appBytesListener, tag = "app")
HopcastSDK.setOnlineEventListener(onlineListener, tag = "app")     // online / hybrid
```

Listeners are registered under a `tag` so different components can observe
independently (`remove…Listener(tag)` to unregister). **Every callback is delivered on the
main thread.** Most listener methods have a default empty implementation — override only
what you need.

### 2.6 Offline mode: automatic Bluetooth LE + Wi-Fi

There is no transport to choose: the SDK finds nearby phones over Bluetooth LE, carries
messages and small files over Bluetooth, and moves large files to Wi-Fi by itself whenever
it can (section 2.7).

```kotlin
HopcastSDK.startSharing(discoveryListener)   // or enableOfflineMode(): advertise + discover
HopcastSDK.stopSharing()                     // or disableOfflineMode()
```

**Discovery** — the listener always receives the full current snapshot, one `Neighbor` per
phone whatever the number of links:

```kotlin
object : DeviceDiscoveryListener {
    override fun onNeighborsChanged(neighbors: List<Neighbor>) { /* neighbor.endpointId, neighbor.displayName */ }
}
```

**Connection** — a recipient must be connected before you send to it:

```kotlin
HopcastSDK.inviteNeighbors(listOf(neighbor.endpointId))

// Receiver side (ConnectionListener), unless setAutoAcceptConnections(true):
override fun onIncomingConnectionRequest(neighbor: Neighbor) {
    HopcastSDK.acceptInvitation(neighbor.endpointId)   // or rejectInvitation
}
override fun onConnectionStateChanged(state: ConnectionState, neighbor: Neighbor) { }
```

`HopcastSDK.connectedPeers` lists the established links; `disconnect(endpointId)` closes one.

**What can I send to this peer?** `HopcastSDK.peerInfo(endpointId)` returns a `PeerInfo`
(or `null` for an unknown peer); `PeerLinksListener.onPeerLinksChanged(peer)` reports
changes:

| Field | Meaning |
|---|---|
| `neighbor` | the same `Neighbor` as in `onNeighborsChanged` |
| `platform` | `PeerPlatform.ANDROID`, `IOS` or `UNKNOWN` |
| `links` | links established now: `PeerLink.BLUETOOTH`, `PeerLink.WIFI` |
| `wifiCapabilities` | Wi-Fi technologies the peer offers (`wifi:p2p`, `wifi:aware`, `wifi:nw`) |
| `maxFileBytes` | largest total size sendable **now**; `null` = no limit (Wi-Fi channel open). Over Bluetooth: the smaller of both sides' caps |
| `canUpgradeToWifi` | `true`: a send above `maxFileBytes` **waits for Wi-Fi**; `false` (iPhone, Wi-Fi off, API < 29): it is refused with `TOO_LARGE_FOR_BLUETOOTH` |
| `isForeground` | the peer app is in the foreground |
| `alias` | human name of a peer whose `displayName` is a backend id (online / hybrid). Show `alias ?: neighbor.displayName` |

**Send files** with `trySendFiles`, which tells you why a send was refused:

```kotlin
val result = HopcastSDK.trySendFiles(listOf(endpointId), listOf(file1, file2))
when (result) {
    is SendFilesResult.Started -> { /* result.transferId; outcome via TransferListener */ }
    is SendFilesResult.Refused -> { /* result.reason: SendRefusalReason */ }
}
```

| `SendRefusalReason` | Meaning |
|---|---|
| `NOT_READY` | not provisioned, not built, or `integrationError` set |
| `SOURCE_UNREADABLE` | a source file is missing or unreadable |
| `NO_CONNECTED_RECIPIENT` | no recipient is connected |
| `TOO_LARGE_FOR_BLUETOOTH` | a recipient reachable over Bluetooth only, with no possible Wi-Fi, cannot take that total size. One such recipient refuses the whole send |

A refused send creates nothing, sends nothing and **emits no event**. The legacy
`sendFiles(…)` (returns `String?`) is still available; for a send too large for Bluetooth it
returns a transfer id followed by `TRANSFER_FAILED` + `TransferFailed(TOO_LARGE_FOR_BLUETOOTH)`
for every recipient. Both accept optional `metadata: ByteArray?` (delivered as
`TransferInvitation.customMetadata`) and a per-call `disconnectAfterTransfer`.

**Small messages** (≤ 24 000 bytes, no invitation, no transfer events):

```kotlin
val queued: Boolean = HopcastSDK.sendBytes(listOf(endpointId), "hello".toByteArray())

HopcastSDK.setOnAppBytesReceivedListener(OnAppBytesReceivedListener { fromPeer, bytes ->
    // fromPeer: Neighbor
}, "app")
```

**Receive files** (unless auto-accepted):

```kotlin
override fun onTransferInvitation(invitation: TransferInvitation) {
    // invitation.sender, invitation.files, invitation.totalBytes, invitation.customMetadata
    HopcastSDK.acceptTransfer(invitation.transferId)   // or rejectTransfer
}
```

**Large payloads waiting for Wi-Fi** — `PendingPayloadListener`:

- receiver: `onPendingPayload(pending)`, **once per `transferId`**: a large payload waits for
  Wi-Fi (`pending.sender`, `totalBytes`, `fileCount`, `mimeType`, `expiresAtMs`, `upgrade`).
  The right moment to post a notification. The regular invitation (same `transferId`)
  follows over Wi-Fi.
- sender: `onOutgoingPendingPayload(transferId, recipient, expiresAtMs, upgrade)` (default
  no-op): your send is parked waiting for Wi-Fi (`upgrade = IN_PROGRESS`), or until the
  receiver is in the foreground (`DEFERRED_UNTIL_FOREGROUND`). It is not refused; show
  "waiting for Wi-Fi".

**Cancel** — `HopcastSDK.cancelTransfer(transferId)` works on either side and in every
sender-side state (waiting for acceptance, waiting for Wi-Fi, in flight). The SDK then
reports `TRANSFER_CANCELLED` once per recipient and nothing else for that transfer, so you
may delete the source file right after.

#### Complete example

```kotlin
import android.app.Activity
import android.content.Intent
import androidx.core.app.ActivityCompat
import androidx.core.content.ContextCompat
import fr.hopcast.sdk.HopcastIntegrationException
import fr.hopcast.sdk.HopcastSDK
import fr.hopcast.sdk.enums.SendRefusalReason
import fr.hopcast.sdk.enums.TransferErrorReason
import fr.hopcast.sdk.enums.TransferEvent
import fr.hopcast.sdk.enums.TransferState
import fr.hopcast.sdk.listeners.DeviceDiscoveryListener
import fr.hopcast.sdk.listeners.OnAppBytesReceivedListener
import fr.hopcast.sdk.listeners.PendingPayloadListener
import fr.hopcast.sdk.listeners.TransferListener
import fr.hopcast.sdk.model.Neighbor
import fr.hopcast.sdk.model.PendingPayload
import fr.hopcast.sdk.model.SendFilesResult
import fr.hopcast.sdk.model.TransferInvitation
import fr.hopcast.sdk.service.HopcastService
import fr.hopcast.sdk.service.NotificationParameters
import fr.hopcast.sdk.service.ServiceActions
import java.io.File

object Hopcast {
    /** Call once per process. */
    fun start(activity: Activity) {
        try {
            HopcastSDK.Builder("Alice", activity.applicationContext, null, File(activity.cacheDir, "hopcast"))
                .setServiceId("myservice")
                .setAutoAcceptConnections(true)
                .buildOrThrow()
        } catch (e: HopcastIntegrationException) {
            error("Hopcast integration incomplete: ${e.missing}") // manifest / API level, see section 2.1
        }
        val missing = HopcastSDK.getMissingPermissions()
        if (missing.isNotEmpty()) {
            ActivityCompat.requestPermissions(activity, missing.toTypedArray(), 42) // then call start() again
            return
        }
        HopcastSDK.setPendingPayloadListener(object : PendingPayloadListener {
            override fun onPendingPayload(pending: PendingPayload) {
                // receiver: a large payload waits for Wi-Fi — post a notification (once per transferId)
            }
            override fun onOutgoingPendingPayload(
                transferId: String, recipient: Neighbor, expiresAtMs: Long, upgrade: PendingPayload.Upgrade,
            ) {
                // sender: my large send waits for Wi-Fi (not refused); show "waiting for Wi-Fi"
            }
        }, "app")
        HopcastSDK.setOnAppBytesReceivedListener(OnAppBytesReceivedListener { peer, bytes ->
            // small message, ≤ 24 000 bytes
        }, "app")
        HopcastSDK.setTransferListener(object : TransferListener {
            override fun onTransferInvitation(invitation: TransferInvitation) {}
            override fun onTransferStateChanged(transferId: String, isReceiver: Boolean, state: TransferState, peer: Neighbor) {}
            override fun onTransferEvent(event: TransferEvent) {
                if (event is TransferEvent.TransferFailed && event.reason == TransferErrorReason.TOO_LARGE_FOR_BLUETOOTH) {
                    // discovered after the send started: no Wi-Fi possible with this peer; shrink or give up
                }
            }
        }, "app")

        NotificationParameters.notificationTitle = "Nearby sharing"
        ContextCompat.startForegroundService(
            activity, Intent(activity, HopcastService::class.java).setAction(ServiceActions.INIT))

        if (HopcastSDK.isProvisioned) {
            HopcastSDK.startSharing(object : DeviceDiscoveryListener {
                override fun onNeighborsChanged(neighbors: List<Neighbor>) {
                    HopcastSDK.inviteNeighbors(neighbors.map { it.endpointId })
                }
            })
        }
    }

    /** The app decides what to do with a refusal; the SDK only reports it. */
    fun send(file: File, peer: Neighbor) {
        val info = HopcastSDK.peerInfo(peer.endpointId)
        val cap = info?.maxFileBytes
        if (info != null && cap != null && file.length() > cap && !info.canUpgradeToWifi) {
            println("too large for Bluetooth with ${info.alias ?: peer.displayName}: shrink below $cap bytes")
            return
        }
        when (val r = HopcastSDK.trySendFiles(listOf(peer.endpointId), listOf(file))) {
            is SendFilesResult.Started -> println("started ${r.transferId}") // outcome via TransferListener
            is SendFilesResult.Refused -> when (r.reason) {
                SendRefusalReason.TOO_LARGE_FOR_BLUETOOTH -> println("shrink below ${cap ?: 262_144L} bytes")
                SendRefusalReason.NOT_READY,
                SendRefusalReason.SOURCE_UNREADABLE,
                SendRefusalReason.NO_CONNECTED_RECIPIENT -> println("not sent: ${r.reason}")
            }
        }
    }
}
```

### 2.7 How the SDK moves data

One automatic mode (Bluetooth LE + Wi-Fi). Per recipient, decided before anything is
created:

| Peer | Messages (`sendBytes`), small files (≤ `PeerInfo.maxFileBytes`) | Larger files |
|---|---|---|
| Android 0.6.0, Wi-Fi channel already open | Wi-Fi | Wi-Fi |
| Android 0.6.0, Bluetooth only, both sides with Wi-Fi on (API 29+) | Bluetooth | `Started`; a Bluetooth wake-up brings up **Wi-Fi Direct** (Wi-Fi Aware as fallback) and the file leaves over Wi-Fi. Sender: `onOutgoingPendingPayload`, state stays `TRANSFER_INVITED`; receiver: `onPendingPayload`. Kept 10 min, then `CONNECTION_TIMEOUT` |
| Android with Wi-Fi off, or API 26–28 (no Wi-Fi Direct without a dialog) | Bluetooth | **refused**: `Refused(TOO_LARGE_FOR_BLUETOOTH)` |
| iPhone (HopcastKit 0.6.0) | Bluetooth | **refused**: `Refused(TOO_LARGE_FOR_BLUETOOTH)` — no Wi-Fi between Android and iPhone |
| Not connected | `false` | `Refused(NO_CONNECTED_RECIPIENT)` |

**"Too large for Bluetooth" is always explicit** — never a silent stall nor a generic
failure:

| When | `trySendFiles` | Legacy `sendFiles` |
|---|---|---|
| Known before sending (Bluetooth-only peer, no shared Wi-Fi) | `Refused(TOO_LARGE_FOR_BLUETOOTH)`, nothing created, no event | returns a transfer id, then per recipient `TRANSFER_FAILED` + `TransferFailed(TOO_LARGE_FOR_BLUETOOTH)` |
| The recipient answers that it cannot bring Wi-Fi up | `TransferFailed(TOO_LARGE_FOR_BLUETOOTH)` | same |
| While waiting for Wi-Fi, the recipient (still linked over Bluetooth) stops offering any shared Wi-Fi technology (Wi-Fi turned off) | `TransferFailed(TOO_LARGE_FOR_BLUETOOTH)` at once (not after 10 min) | same |
| The Wi-Fi channel was lost between the invitation and the file, and the file exceeds the Bluetooth cap | `TransferFailed(TOO_LARGE_FOR_BLUETOOTH)` | same |

A recipient that disconnects while its transfer waits for Wi-Fi keeps waiting until
expiry (`CONNECTION_TIMEOUT`).

### 2.8 Observing transfers (both modes)

```kotlin
object : TransferListener {
    override fun onTransferStateChanged(transferId: String, isReceiver: Boolean,
                                        state: TransferState, peer: Neighbor) { }
    override fun onTransferEvent(event: TransferEvent) {
        when (event) {
            is TransferEvent.TransferProgress -> { /* event.bytesTransferred / event.totalBytes */ }
            is TransferEvent.FileCompleted    -> { /* event.localPath on the receiver */ }
            is TransferEvent.TransferFailed   -> { /* event.reason: TransferErrorReason */ }
            else -> Unit
        }
    }
}
```

Outcomes are reported **per recipient**: `TRANSFER_FINISHED`, `TRANSFER_CANCELLED`, or
`TRANSFER_FAILED` with a `TransferFailed(reason)` event. Main `TransferErrorReason` values:
`PEER_DISCONNECTED`, `INVITATION_REJECTED`, `SOURCE_UNREADABLE` (the file disappeared after
the send started), `STORAGE_FAILURE`, `PAYLOAD_FAILURE` (link failure, or no progress for
10 s), `TOO_LARGE_FOR_BLUETOOTH`, `CANCELLED`, `CONNECTION_TIMEOUT`; `BACKEND_ERROR` and
`CONTROL_CHANNEL_ERROR` in online mode. Other recipients of a multi-recipient send
continue. Full table: [docs/API.md](docs/API.md#16-failure-reasons-transfererrorreason).

`HopcastSDK.activeTransfers` (`List<ActiveTransfer>`: `transferId`, `isReceiver`, `peer`,
`isQueued`) and `isTransferInProgress(endpointId)` are read-only snapshots; check the
latter before calling `disconnect(endpointId)`, which interrupts transfers on that link.

Exchange reporting to your Hopcast dashboard is automatic in both modes. Reports are
queued durably on the device and delivered when connectivity allows; you have nothing to
implement.

### 2.9 Behaviour by app state

| App state | Bluetooth (discovery, links, `sendBytes`, files ≤ cap) | Wi-Fi Direct / Aware (large files) |
|---|---|---|
| Foreground | yes | yes (Wi-Fi on) |
| Background, `connectedDevice` foreground service running | **yes**, Doze included; iPhone ↔ Android included | **yes**: a wake-up received over Bluetooth is answered and the Wi-Fi Direct group is joined |
| Wi-Fi switched off | yes | no: the sender fails with `TOO_LARGE_FOR_BLUETOOTH` |
| Task swiped from recents | `HopcastService` stops itself: nothing runs until the app is opened again (an app-owned service may choose otherwise) | no |
| Process killed / phone rebooted | nothing until the app starts again | no |

The SDK keeps no wakelock: the foreground service is enough in Doze. A peer whose app
relaunched replaces its stale entry at once when it comes back from the same Bluetooth
address, otherwise within 3 s if the old link stays silent.

### 2.10 Online mode (cloud-orchestrated)

Requires `setMode(Mode.ONLINE_ONLY)` or `Mode.HYBRID` and `setOnlineConfig(OnlineConfig())`
at build time.

```kotlin
HopcastSDK.enableOnlineMode()
HopcastSDK.disableOnlineMode()
```

`OnlineEventListener.onCloudReady(deviceUuid)` fires when the device is connected and
available for orchestration; `onCloudDisconnected()` when it is not (the SDK reconnects
automatically).

**Declare inventory** — which contents this device holds, so it can serve them. Call this
after your own downloads complete, and on app start for contents already on disk:

```kotlin
// infraType = how the content was obtained: WIFI, CELLULAR, D2D or STORED
HopcastSDK.reportDownloadedFile(InfraType.WIFI, listOf("episode-1044"))

// When you delete a content from your cache:
HopcastSDK.reportRemovedFile(listOf("episode-1044"))
```

Contents received through Hopcast itself are declared automatically.

**Request content** — file a *need*:

```kotlin
val needId = HopcastSDK.declareNeed("episode-1044", ttlSeconds = 300)
// Later, if the need is obsolete:
needId?.let { HopcastSDK.cancelNeed(it) }
```

If a nearby device has the content, Hopcast triggers the transfer automatically: the
receiver gets `onFilesToBeDownloaded(fileIds)`, then regular `TransferListener` events, and
the file lands in `cacheDirectory` named after its content id. The sending side has
nothing to do. `onCloudError(reason)` reports orchestration failures. Orchestrated
deliveries use the same Bluetooth / Wi-Fi links and limits as your own offline sends.

**Display names.** In `ONLINE_ONLY` / `HYBRID`, a phone advertises its backend device id
as `Neighbor.displayName` (the cloud matches peers on it). The name given to the Builder
travels next to it: read it with `peerInfo(endpointId)?.alias`.

**Push wake-ups (recommended).** With `firebase-messaging` on your classpath:

- If Hopcast is your app's **only** FCM consumer, keep `OnlineConfig(isSecondaryFcm = false)`
  and declare the SDK's service in your manifest:

  ```xml
  <service
      android:name="fr.hopcast.sdk.internal.online.firebase.HopcastFirebaseMessagingService"
      android:exported="false">
      <intent-filter>
          <action android:name="com.google.firebase.MESSAGING_EVENT" />
      </intent-filter>
  </service>
  ```

- If your app already has its own `FirebaseMessagingService`, use
  `OnlineConfig(isSecondaryFcm = true)` and forward from it:

  ```kotlin
  override fun onMessageReceived(message: RemoteMessage) {
      HopcastSDK.handleFcmMessage(message.data)   // ignores messages that aren't Hopcast's
  }
  override fun onNewToken(token: String) {
      HopcastSDK.handleFcmToken(token)
  }
  ```

### 2.11 Limits

- **Files over Bluetooth: 256 KiB per send** (sum of all files) by default, configurable
  0…2 MiB with `Builder.setBluetoothMaxFileBytes` (`0` = never send files over Bluetooth);
  the effective cap with a peer is the smaller of both sides (`PeerInfo.maxFileBytes`).
  256 KiB take 7–20 s on an established link.
- **End-to-end padding**: the cap applies to what the SDK sends. If your app encrypts and
  pads (size buckets), size the plaintext so that the padded ciphertext stays under the cap.
- Android ↔ iPhone: Bluetooth only, so a file above the cap to an iPhone is refused
  (`TOO_LARGE_FOR_BLUETOOTH`).
- `sendBytes`: ≤ 24 000 bytes per call. 8 simultaneous Bluetooth links. One Wi-Fi Direct
  group at a time. A large payload waits for Wi-Fi at most 10 min.
- `customMetadata` larger than 2 048 bytes is not carried by the Bluetooth wake-up
  (`PendingPayload.customMetadata == null`); it still arrives with the invitation.
- Security: the Bluetooth link is not encrypted and the Wi-Fi Direct / Aware channel carries
  frames without TLS (WPA2 / Aware PSK only). **Encrypt private content end to end in your
  app.**
- Android advertisements use the Bluetooth SIG test company ID `0xFFFF` (provisional, to
  be replaced by an assigned ID).

### 2.12 Migrating from 0.5.2

1. Bump the dependency to `0.6.0` and set your app's `minSdk` to 26. No public declaration
   of 0.5.2 was removed or changed.
2. **Transport**: 0.5.2 used Google Nearby Connections; 0.6.0 uses the automatic
   Bluetooth LE + Wi-Fi mode, which reaches iPhones. **A 0.6.0 phone does not see a 0.5.2
   phone** (and vice versa). During a mixed-version rollout only, keep the old behaviour
   with the deprecated escape hatch `Builder.setOfflineTransport(OfflineTransport.NEARBY)`
   (0.5.2 requirements, Google Play Services, no iPhone), then remove it once every phone
   runs 0.6.0. Nearby-only features (auto-sync `ContentProvider`, `setTransferWatchdog`,
   `setAutoDisconnectAfterTransfer`, bulk sends and their `BulkSendStarted` /
   `BulkSendFinished` events, telemetry endpoint) only work in that mode.
3. **Send to connected peers.** In the default mode, `trySendFiles` to a peer that is not
   connected is refused with `NO_CONNECTED_RECIPIENT` (0.5.2 queued a bulk send and
   connected for you): call `inviteNeighbors` first, or use `setAutoAcceptConnections(true)`.
4. **New requirements** ([section 2.1](#21-requirements-checked-by-the-sdk)): device API
   26+, a `connectedDevice` foreground service (declare `HopcastService` or type your own
   service; 0.5.2 suggested `dataSync|connectedDevice`), merged permissions kept. Check
   `HopcastSDK.integrationError` after `build()` or use `buildOrThrow()`. The merged
   manifest gains `FOREGROUND_SERVICE_CONNECTED_DEVICE` and `CHANGE_NETWORK_STATE`.
5. **Enum gains a value**: `TransferErrorReason.TOO_LARGE_FOR_BLUETOOTH`. A Kotlin `when`
   over `TransferErrorReason` used as an expression (or a statement without `else`) must add
   an `else` branch.
6. **Per-recipient outcomes** on every transport, `NEARBY` included: a rejected invitation
   ends in `TRANSFER_FAILED` + `TransferFailed(INVITATION_REJECTED)` (0.5.2:
   `TRANSFER_CANCELLED`); a recipient leaving mid-send always gets `TRANSFER_FAILED` +
   `TransferFailed(PEER_DISCONNECTED)`. Update UI code that treated `TRANSFER_CANCELLED` as
   "rejected".
7. Prefer `trySendFiles` to `sendFiles` to get typed refusals; read `peerInfo(endpointId)`
   (`maxFileBytes`, `canUpgradeToWifi`) before sending media to a Bluetooth-only peer.
8. Deprecations unchanged since 0.5.2: `Builder.setAutoAcceptTransfers` →
   `setIncomingTransferPolicy`; `setTransferHandoffListener(listener)` →
   `setTransferHandoffListener(listener, tag)`.

### 2.13 Lifecycle

```kotlin
HopcastSDK.release()    // tears everything down (also clears integrationError); rebuild with the Builder to use again
```

The device identity and the queued exchange reports survive `release()`.

---

## 3. API quick reference

Complete reference, with the iOS equivalents: [docs/API.md](docs/API.md).

| Area | API |
|---|---|
| Identity | `provision(sdkKey, userId, callback)`, `provision(context, sdkKey, userId, callback)`, `isProvisioned`, `clearIdentity()`, `deviceUuid` |
| Setup | `Builder(deviceId, context, lifecycleOwner, cacheDirectory)` → `setMode`, `setServiceId`, `setAutoAcceptConnections`, `setIncomingTransferPolicy`, `setBluetoothMaxFileBytes`, `setOnlineConfig`, `build()`, `buildOrThrow()` |
| Requirements | `integrationError`, `HopcastIntegrationException.missing`, `IntegrationRequirement` (`MinApiLevel`, `ManifestPermission`, `ForegroundService`), `getRequiredPermissions()`, `getMissingPermissions()` |
| Modes | `enableOfflineMode()`, `disableOfflineMode()`, `enableOnlineMode()`, `disableOnlineMode()`, `mode`, `offlineTransport` (read-only) |
| Discovery, connection | `startSharing(listener)`, `stopSharing()`, `inviteNeighbors(endpointIds)`, `acceptInvitation(endpointId)`, `rejectInvitation(endpointId)`, `disconnect(endpointId)` |
| Peers | `peerInfo(endpointId)` → `PeerInfo`, `connectedPeers` |
| Sending | `trySendFiles(endpointIds, files, metadata, disconnectAfterTransfer)` → `SendFilesResult` (`Started`, `Refused(SendRefusalReason)`), `sendFiles(…)`, `sendBytes(endpointIds, bytes)`, `cancelTransfer(transferId)` |
| Receiving | `acceptTransfer(transferId)`, `rejectTransfer(transferId)` |
| State (read-only) | `activeTransfers`, `isTransferInProgress(endpointId)` |
| Online | `reportDownloadedFile(infraType, contentIds)`, `reportRemovedFile(contentIds)`, `declareNeed(contentId, ttlSeconds)`, `cancelNeed(needId)`, `handleFcmToken(token)`, `handleFcmMessage(data)` |
| Listeners | `setDeviceDiscoveryListener`, `setConnectionListener`, `setTransferListener`, `setPendingPayloadListener`, `setPeerLinksListener`, `setOnAppBytesReceivedListener`, `setNeighborArrivalListener`, `setOnlineEventListener`, `setTransferHandoffListener` (+ matching `remove…` calls) |
| Foreground service | `HopcastService`, `ServiceActions` (`INIT`, `ENABLE_OFFLINE`, `DISABLE_OFFLINE`, `ENABLE_ONLINE`, `DISABLE_ONLINE`), `NotificationParameters` |
| Misc | `isWifiEnabled()`, `runProtocolSelfCheck()`, `release()` |

---

## 4. Troubleshooting

- **`build()` did not start the SDK / every send returns `Refused(NOT_READY)`** — read
  `HopcastSDK.integrationError?.missing` (or use `buildOrThrow()` in development): it names
  the missing API level, manifest permission or `connectedDevice` foreground service
  ([section 2.1](#21-requirements-checked-by-the-sdk)). Also check `isProvisioned`.
- **Build fails: "requires core library desugaring"** — enable it (section 1.2).
- **Build fails: "N files found with path 'META-INF/INDEX.LIST'"** — add the `packaging`
  excludes from section 1.2.
- **Gradle can't find `fr.hopcast:sdk-hopcast-android`** — the `maven(...)` repository must
  be declared where your project resolves dependencies (`settings.gradle(.kts)` with
  `dependencyResolutionManagement`, or `allprojects` in legacy projects).
- **Devices don't see each other** — both apps must use the same `serviceId` and SDK 0.6.0
  (a 0.6.0 phone does not see a 0.5.2 phone, [section 2.12](#212-migrating-from-052)),
  `getMissingPermissions()` must be empty, and Bluetooth must be on. Use physical devices.
- **Nothing happens in the background** — the `connectedDevice` foreground service must be
  running (started from a visible activity after the Bluetooth permissions were granted);
  swiping the task away stops `HopcastService`.
- **`Refused(TOO_LARGE_FOR_BLUETOOTH)`** — the recipient is an iPhone, has Wi-Fi off, or runs
  Android 8–9 (API 26–28): shrink the file under `peerInfo(endpointId).maxFileBytes`.
- **`Refused(NO_CONNECTED_RECIPIENT)`** — connect first (`inviteNeighbors`, accepted by the
  peer) and check `connectedPeers`.
- **A large file stays "invited" for a long time** — it waits for Wi-Fi
  (`onOutgoingPendingPayload`); it leaves when the receiver brings Wi-Fi up, or fails with
  `CONNECTION_TIMEOUT` after 10 min.
- **Every call is a no-op** — `provision` has not succeeded on this device yet. Check
  `isProvisioned` and your SDK key.
- **`declareNeed` returns null** — the SDK is not provisioned, or the mode does not include
  the online flow (or no `OnlineConfig` was set).
- **Online transfers don't start** — both devices must have online mode enabled, be within
  range of each other, and the serving device must hold the content (declared via
  `reportDownloadedFile`, file present in `cacheDirectory` under the content id).
- **Online mode never reaches `onCloudReady` (0.5.1)** — fixed in 0.5.2; upgrade.

## Support

contact@hopcast.io — © Hopcast. See [LICENSE](LICENSE).
