# Changelog

## 0.7.2 — 2026-12-03

First public 0.7.x on Android (previous public release: 0.6.0). It contains Watch Together (developed as 0.7.0,
never published separately), the SDK key kill switch (0.6.1, never published separately) and two fixes of file
sending. Interoperates with iOS HopcastKit 0.7.2.

```kotlin
implementation("fr.hopcast:sdk-hopcast-android:0.7.2")
// Optional, only if you use Media3 / ExoPlayer (ready-made PlayerClock):
implementation("fr.hopcast:sdk-hopcast-android-media3:0.7.2")
```

### Highlights

- **Watch Together**: synchronized group playback of one media between nearby devices, interoperable with iOS
  HopcastKit 0.7.2. Opt-in with `HopcastSDK.Builder.setWatchTogetherEnabled(true)`; off by default.
  - One device hosts a local file or an HTTP(S) stream (`WatchTogetherSource.LocalFile` / `Http`, with per-device
    headers and `sourceGroupId`); nearby devices get an invitation, join, open a local playback URL in the app's
    own player and play in sync (a few tens of milliseconds). Play, pause, seek and rate are shared.
  - Any participant can control playback or stop the session for everyone (`end()`). A leading device that leaves
    hands over at once; one that disappears is replaced after a short grace period.
  - The media is shared between nearby Android devices over Wi-Fi peer-to-peer, so a server stream is downloaded
    about once per group. HTTP headers and credentials stay on the device. A device reachable only over Bluetooth
    gets playback control but no media data.
  - New package `fr.hopcast.sdk.watchtogether`: `WatchTogether` (`host`, `join`, `setInvitationListener`,
    `invitations`, `currentSession`, `isAvailable`), `WatchTogetherSession`, sources, states, events, end reasons,
    `WatchTogetherError`, `PlayerClock`.
  - **New optional artifact `fr.hopcast:sdk-hopcast-android-media3:0.7.2`** providing `Media3PlayerClock`. It
    does not depend on the SDK or on Media3: the app brings `fr.hopcast:sdk-hopcast-android` and its own Media3 version.
- **Kill switch**: when the SDK key is revoked (`403 {"error":"sdk key revoked"}` on token refresh) the SDK shuts
  down for good (MQTT, device-to-device, reporting), purges its credentials, keeps the local reporting queue and
  notifies the app once on the main thread. New: `HopcastSDK.setSdkDisabledListener(listener)`,
  `HopcastSDK.isDisabled`, `SdkDisabledReason` (`SDK_KEY_REVOKED`), `HopcastIdentityException.SdkDisabled`. Every
  API is then a silent no-op; only a build shipping a new SDK key brings the SDK back (through `provision`). A
  running Watch Together session ends with `Ended(SdkDisabled)`.
- **A send connects by itself.** On the Bluetooth LE transports (the default), `trySendFiles` / `sendFiles` refused
  with `NO_CONNECTED_RECIPIENT` any recipient not currently connected, although the ids given by the discovery
  listener are discovered neighbors, not connected ones: after a first transfer with `disconnectAfterTransfer`, or
  after an app restart, the next send failed. Now a known (discovered or previously connected) recipient that is
  not connected is invited by the SDK itself (as `inviteNeighbors` does) and the send returns
  `Started(transferId)`; the transfer to it starts once the link is up.
  - No link within **25 s**, or connection refused by the peer: that recipient fails through the normal events,
    `TRANSFER_FAILED` + `TransferFailed(CONNECTION_TIMEOUT)`.
  - Mixed send (connected + to link): one transfer, one invitation. It leaves once every recipient is linked, or at
    the 25 s mark for those that are (the others fail with `CONNECTION_TIMEOUT`). Connected recipients may
    therefore wait up to 25 s in a mixed send.
  - `NO_CONNECTED_RECIPIENT` only when none of the ids is connected or known (or sharing is off).
    `SOURCE_UNREADABLE` and `NOT_READY` are unchanged.
  - `TOO_LARGE_FOR_BLUETOOTH` for a not-yet-linked recipient: refused up front only if the SDK already knows the
    peer state; otherwise decided once linked (Wi-Fi upgrade: usual pending flow; Bluetooth cannot carry the files:
    that recipient fails with `TransferErrorReason.TOO_LARGE_FOR_BLUETOOTH`).
  - Legacy `sendFiles` follows the same rules (a transfer id instead of `null` for known recipients). Re-sending
    after an automatic disconnect works. Calling `inviteNeighbors` before sending is now optional (still useful to
    warm the link up). The deprecated `NEARBY` transport is unchanged.
- **Fast link kept while an invitation awaits the recipient's decision** (a recipient can take its time to
  accept). On the Bluetooth LE transports, a file that needs Wi-Fi failed when the recipient took more than 30 s to
  accept: the Wi-Fi channel opened for the transfer was torn down as idle, and the sender failed with a misleading
  `TOO_LARGE_FOR_BLUETOOTH`. Both sides now keep that channel up while the decision is pending (up to 5 min;
  released on accept, reject, cancel, failure). If the channel is gone anyway when the recipient accepts, the sender
  upgrades to Wi-Fi again before sending; it fails only if that upgrade does not succeed within 45 s
  (`CONNECTION_TIMEOUT`), or with `TOO_LARGE_FOR_BLUETOOTH` only when the recipient can no longer use Wi-Fi. Present
  since 0.6.0.
- Docs: `Builder.setAutoDisconnectAfterTransfer` is honoured by the Nearby transport only; on the Bluetooth LE
  transports a link is dropped after a send only when that send passes `disconnectAfterTransfer = true` (KDoc
  corrected, behaviour unchanged).

### Compatibility

- No public declaration of 0.6.0 was removed or changed; no new enum value in existing enums. No new manifest entry
  or permission compared to 0.6.0. Wire protocol unchanged: a 0.7.2 device exchanges files and messages with 0.6.0
  peers (the send fix is on the sender side; 0.6.0 devices do not take part in Watch Together).
- Watch Together needs the automatic Bluetooth LE + Wi-Fi mode (not `NEARBY`) and cleartext traffic to `127.0.0.1`
  for the loopback playback URL (allowed by default).
- Migration: handle `TransferFailed(CONNECTION_TIMEOUT)` per recipient (offer a retry); drop any "invite first, then
  retry" path built on `NO_CONNECTED_RECIPIENT`; do not assume `Started` means "the peer is connected". If a 25 s
  delay for connected recipients matters, send to connected and not-yet-connected recipients in separate calls.
- Sealed classes (`WatchTogetherState`, `WatchTogetherEvent`, …) may gain subclasses: keep an `else` branch.

### Known limits

- Files over Bluetooth: 256 KiB per send by default (0…2 MiB). No Wi-Fi between Android and iPhone.
- Watch Together: data between devices only over fast local links (Wi-Fi on, no hotspot); a local file hosted on an
  iPhone cannot reach Android guests (and the reverse): host a server stream for mixed groups; one session per
  device; sources are a local file or an HTTP(S) origin answering byte ranges with `206`. Multi-phone radio
  behaviour and long background suspension were validated on JVM tests: validate your own scenarios before
  shipping.
- Security: the Bluetooth link is not encrypted and the Wi-Fi Direct / Aware channel carries frames without TLS.
  Encrypt private content end to end in the app.

## 0.6.0 — 2026-11-04

### Highlights

- **No transport to choose.** The SDK runs one automatic mode, Bluetooth LE + Wi-Fi (API 26+):
  - **Android ↔ iPhone**: discovery, messages (`sendBytes`) and files up to the Bluetooth cap with iPhones running
    HopcastKit 0.6.0 (shared protocol v1).
  - Android ↔ Android: large files over Wi-Fi Direct (API 29+, no system dialog) or Wi-Fi Aware, woken over
    Bluetooth first; the sender is told the file waits for Wi-Fi.
  - Background and Doze with a `connectedDevice` foreground service (the SDK's `HopcastService` or your own); no
    wakelock.
- **Requirements are enforced, never silently degraded.** `build()` checks API level, merged manifest permissions
  and the `connectedDevice` foreground service; a gap is reported as a typed `HopcastIntegrationException`
  (`HopcastSDK.integrationError`, or thrown by `Builder.buildOrThrow()`) naming each missing
  `IntegrationRequirement`, and the offline engine does not start. Runtime permissions the user has not granted
  are a separate state: `HopcastSDK.getMissingPermissions()`.
- **The SDK proposes, the app decides.**
  - `peerInfo(endpointId)` / `PeerLinksListener`: platform, links, Wi-Fi technologies, largest file sendable now
    (`maxFileBytes`), whether a larger file will wait for Wi-Fi (`canUpgradeToWifi`), foreground state and human
    name (`alias`) of each neighbor.
  - `trySendFiles` → `SendFilesResult` with a typed `SendRefusalReason` (`NOT_READY`, `SOURCE_UNREADABLE`,
    `NO_CONNECTED_RECIPIENT`, `TOO_LARGE_FOR_BLUETOOTH`): a refused send creates nothing and emits nothing.
  - **"Too large for Bluetooth" is always explicit**: refused up front when known, otherwise
    `TransferFailed(TOO_LARGE_FOR_BLUETOOTH)` (new `TransferErrorReason`) when the receiver cannot bring Wi-Fi up,
    when Wi-Fi becomes impossible while waiting, or when Wi-Fi drops before the file leaves. The legacy
    `sendFiles` returns a transfer id followed by `TRANSFER_FAILED` events for the same case.
  - Precise per-recipient outcomes (`INVITATION_REJECTED`, `PEER_DISCONNECTED`, `SOURCE_UNREADABLE`…) and a
    `cancelTransfer` that covers every sender-side state.
- **Bluetooth wake for large payloads**: `PendingPayloadListener.onPendingPayload` (receiver, once per transfer)
  and the new `onOutgoingPendingPayload` (sender: waiting for Wi-Fi, or deferred until the receiver is in the
  foreground).
- New: `Builder.setBluetoothMaxFileBytes`, `HopcastSDK.offlineTransport`.


### Fixes

- Bluetooth LE: a file no longer stays at 100 % then fails after 10 s (`PAYLOAD_FAILURE`, "dead (no PONG)") while the receiver gets it later: the sender keeps at most 16 KiB of file data ahead of the last PONG and inserts a PING every 4 KiB (no wire format change).

### Compatibility

- No public declaration of 0.5.2 was removed or changed; `setOfflineTransport` is only deprecated.
- **Transport change for 0.5.2 apps**: 0.5.2 used Google Nearby Connections; 0.6.0 uses Bluetooth LE + Wi-Fi by
  default. A 0.6.0 phone and a 0.5.2 phone do not see each other. During a mixed rollout, set
  `setOfflineTransport(OfflineTransport.NEARBY)` and remove it once every phone runs 0.6.0.
- **New requirements** (see [Requirements checked by the SDK](README.md#21-requirements-checked-by-the-sdk)): device on API 26+,
  a `connectedDevice` foreground service declared by the app, merged permissions kept. Check
  `HopcastSDK.integrationError` after `build()` or use `buildOrThrow()`.
- **Behaviour change on every transport, `NEARBY` included**: a rejected invitation now ends in
  `TRANSFER_FAILED` + `TransferFailed(INVITATION_REJECTED)` for that recipient (0.5.2: `TRANSFER_CANCELLED`); a
  recipient leaving mid-send always gets `TRANSFER_FAILED` + `TransferFailed(PEER_DISCONNECTED)` (0.5.2: sometimes
  no event). Update UI code that read `TRANSFER_CANCELLED` as "rejected".
- `TransferErrorReason` gains `TOO_LARGE_FOR_BLUETOOTH`: a Kotlin `when` over it used as an expression (or a
  statement without `else`) needs an `else` branch. `SendRefusalReason` (new in 0.6.0) has the same value.
- **Merged manifest**: adds `FOREGROUND_SERVICE_CONNECTED_DEVICE`, `CHANGE_NETWORK_STATE` and optional
  `uses-feature` entries (`bluetooth_le`, `wifi.direct`, `wifi.aware`). Apps targeting API 34+ declare the
  `connectedDevice` foreground service use in the Play Console. Do not remove SDK permissions with
  `tools:node="remove"`: `build()` reports them as missing.
- Deprecations unchanged since 0.5.2 (`setAutoAcceptTransfers`, single-argument `setTransferHandoffListener`).
- Full list and cross-platform table: [docs/API.md](docs/API.md). Migration:
  [Migrating from 0.5.2](README.md#212-migrating-from-052).

### Known limits

- Files over Bluetooth: **256 KiB per send** by default (0…2 MiB), 7–20 s per 256 KiB. End-to-end padding added by
  the app counts toward the cap.
- No Wi-Fi between Android and iPhone: a larger file to an iPhone is refused (`TOO_LARGE_FOR_BLUETOOTH`).
- Security: the Bluetooth link is not encrypted, and the Wi-Fi Direct / Aware channel carries frames without TLS
  (protocol v1; WPA2 / Aware PSK only). Encrypt private content end to end in the app.
- Advertisements use the Bluetooth SIG test company ID `0xFFFF` (provisional; to be replaced by an assigned ID).
- Swiping the task away stops `HopcastService`.
- 8 simultaneous Bluetooth links, one Wi-Fi Direct group at a time, `pending` kept 10 min.
- Nearby-only features (auto-sync, `setTransferWatchdog`, bulk-send events, telemetry) work only in the deprecated
  `NEARBY` mode.
- Not measured yet: Wi-Fi Direct upgrade while the receiver is in Doze (designed for, Bluetooth part validated).


## 0.5.2 — 2026-10-29

Fixes for issues reported on Pixel 8a (Android 17) / Redmi (Android 15) with AGP 8.13 and
R8 full mode.

- **Online mode works out of the box**: the POM now declares `io.netty:netty-codec-http`
  (the MQTT-over-WebSocket transport, optional in the MQTT client). In 0.5.1 the `wss://`
  connection failed and `onCloudReady` never fired.
- **Minified apps**: the device-to-device protocol no longer uses reflection, so it is
  immune to the app's R8 pass (fixes `ClassCastException: LinkedTreeMap cannot be cast to
  …`, and transfers never completing). Wire format unchanged and identical between debug
  and release builds; 0.5.2 interoperates with 0.5.1 debug builds.
- Consumer rules now cover HiveMQ / Netty / JCTools (fixes `Can't find
  '[toLeakAwareBuffer]'`) and the OkHttp / Netty optional classes (`-dontwarn`); no rule
  needed in the app.
- New `HopcastSDK.runProtocolSelfCheck()` to verify a release build.
- **Connection reuse**: `setAutoDisconnectAfterTransfer(false)` now also keeps the link
  after bulk sends, so consecutive sends to the same peer skip the connection and Wi-Fi
  upgrade (13–16 s across networks). Without the call, behaviour is unchanged.
- **Concurrency**: duplicate connection requests are ignored and "already connected" is
  treated as success; cloud-orchestrated sends are serialized per peer; the SDK never tears
  down a link another transfer (or a queued send) still uses.
- New read-only state: `HopcastSDK.connectedPeers`, `activeTransfers`
  (`ActiveTransfer`), `isTransferInProgress(endpointId)`.
- `HopcastService` now handles `ServiceActions.ENABLE_ONLINE` / `DISABLE_ONLINE`.
- `androidx.lifecycle:lifecycle-runtime` is exposed as an `api` dependency
  (`Builder` takes a `LifecycleOwner`): apps without AppCompat compile.
- Documented: mobile hotspot on → Wi-Fi data link unavailable, transfers stay on
  Bluetooth (OS limitation).

## 0.5.1 — 2026-10-14

First public binary distribution, as a static Maven repository (`maven/`).

- Online mode: cloud-orchestrated device-to-device delivery over MQTT (needs/has,
  automatic transfers, FCM wake-up), same protocol as the iOS SDK.
- Offline mode: manual AirDrop-like discovery, connection and file transfer on Google
  Nearby Connections, fully functional without internet. `HYBRID` mode runs both.
- Shared device identity: `provision` is idempotent, with a `Context` overload usable
  before `build()`; `clearIdentity()`; typed `HopcastIdentityException` failures.
- Exchange reporting for both modes, each record tagged `online` / `offline`; durable
  queue with backoff, flushed automatically.
- Tagged transfer-handoff listeners (`setTransferHandoffListener(listener, tag)`).
- Advertising / discovery resume when the app returns to the foreground.
- Hardened release build (R8); public API and service classes preserved for host apps.

Requires core library desugaring and, for online / hybrid mode, `firebase-messaging` in
the host app — see the README installation section.
