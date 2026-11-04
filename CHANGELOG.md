# Changelog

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
