# Hopcast native SDKs 0.7.2 — public API reference

*Android `fr.hopcast:sdk-hopcast-android:0.7.2` (+ optional `fr.hopcast:sdk-hopcast-android-media3:0.7.2`) ·
iOS `HopcastKit` 0.7.2 · released 2026-12-03. The cross-platform API below is the 0.6.0 API plus the 0.7.2
changes (§ 11); Watch Together: § 10. Android integration guide: [README](../README.md#2-integration-guide). iOS:
[Hopcast/hopcast-sdk-ios](https://github.com/Hopcast/hopcast-sdk-ios).*

## 0. Contract

- **Stable.** Every public name of the 0.6.0 API listed here still exists in 0.7.2 with the same signature.
  Releases only add; they never rename or remove an entry (0.7.2 behaviour changes: § 11).
- **No break from the previous public releases** (iOS 0.4.1, Android 0.5.2): every public declaration of those
  releases still exists with the same signature. Deprecations and behaviour changes: § 9.
- **One automatic mode, no transport to choose.** The SDK picks the link: Bluetooth LE for discovery, wake-up,
  messages and small files; it switches silently to peer-to-peer Wi-Fi for large files whenever the peer can be
  reached that way (iPhone ↔ iPhone: Network.framework / AWDL; Android ↔ Android: Wi-Fi Direct, Wi-Fi Aware as
  fallback). iPhone ↔ Android uses Bluetooth only (files up to the Bluetooth cap) (§ 2).
- **The SDK imposes its requirements.** It never degrades silently: a missing integration requirement
  (`Info.plist` key, manifest permission, foreground service, API level) is reported by `build()` as a typed
  error naming each missing item, and the device-to-device engine is not started (§ 7).
- **The SDK proposes, the app decides.** The SDK exposes what each neighbor can do right now (links, file size
  limit, whether Wi-Fi can come, foreground state) and reports precise outcomes (typed refusals, typed failure
  reasons). It holds no product policy: compressing a file under the Bluetooth cap, waiting for Wi-Fi, sending to
  fewer recipients, cancelling the remaining copies of a message are app decisions.
- **Naming.** Same concepts, same names on both platforms; each language keeps its conventions
  (`camelCase` enum cases in Swift, `UPPER_SNAKE` in Kotlin; labelled arguments in Swift).
- **Threading.** Every listener is called on the main thread on both platforms.
- **Gating.** Until `provision(…)` succeeded once, the SDK is inert: D2D, online and reporting calls no-op
  (`trySendFiles` returns `refused(notReady)` / `Refused(NOT_READY)`).

## 1. Cross-platform equivalence table

### 1.1 Identity, lifecycle, integration requirements

| Concept | iOS (Swift, `enum HopcastSDK`) | Android (Kotlin, `object HopcastSDK`) |
|---|---|---|
| Enrol the device once | `provision(sdkKey:userId:completion:)` | `provision(sdkKey, userId) { result -> }`, `provision(context, sdkKey, userId, cb)` |
| Enrolled? | `isProvisioned: Bool` | `isProvisioned: Boolean` |
| Forget identity | `clearIdentity()` | `clearIdentity()` |
| Backend device id | `deviceUuid: String` | `deviceUuid: String` |
| Build (once per process) | `builder(deviceId:cacheDirectory:)…build()` | `Builder(deviceId, context, lifecycleOwner?, cacheDir)…build()` |
| Build, throwing on a missing requirement (**new**) | `buildOrThrow() throws` (throws `HopcastIntegrationError`) | `buildOrThrow()` (throws `HopcastIntegrationException`) |
| Missing requirements after `build()` (**new**) | `integrationError: HopcastIntegrationError?` | `integrationError: HopcastIntegrationException?` |
| What is missing (**new**) | `HopcastIntegrationError.missing: [IntegrationRequirement]` | `HopcastIntegrationException.missing: List<IntegrationRequirement>` |
| Requirement kinds (**new**) | `IntegrationRequirement`: `.infoPlistKey(String)`, `.backgroundMode(String)`, `.bonjourService(String)` | `IntegrationRequirement`: `ManifestPermission(permission)`, `ForegroundService(service, type)`, `MinApiLevel(required, actual)` |
| Requirements to declare | `requiredPermissions: [String]` (Info.plist keys) | `getRequiredPermissions(): List<String>` (runtime permissions) |
| Runtime permissions still to request (**new**) | — (iOS prompts by itself on first use) | `getMissingPermissions(): List<String>` |
| Release everything | `release()` (also clears `integrationError`) | `release()` (same) |
| Configured mode | `mode: Mode` | `mode: Mode` |
| Effective links (diagnostics, read-only) | `offlineTransport: OfflineTransport?` | `offlineTransport: OfflineTransport` |
| Start / stop offline radios | `enableOfflineMode()` / `disableOfflineMode()`, `startSharing(listener:)` / `stopSharing()` | same names |
| Start / stop online subsystem | `enableOnlineMode()` / `disableOnlineMode()` | same names |

While `integrationError` is set: no engine exists; `startSharing`, `enableOfflineMode`, `enableOnlineMode` do
nothing, `trySendFiles` returns `refused(notReady)`, `sendFiles` returns `nil` / `null`, `connectedPeers` is
empty. Provisioning keeps working. Fix the integration and relaunch.
Android: a runtime permission the user has not granted yet is **not** an integration error; the engine is built
and the app requests `getMissingPermissions()` before `startSharing()`.

### 1.2 Builder (configuration)

| Option | iOS | Android | Default |
|---|---|---|---|
| Service id (peers must match) | `setServiceId(_:)` | `setServiceId(…)` | bundle id / package name |
| Bluetooth file cap (bytes) | `setBluetoothMaxFileBytes(_: Int)` | `setBluetoothMaxFileBytes(Long)` / `(Int)` | 262 144 (256 KiB), clamped to 0…2 097 152; `0` = never send files over Bluetooth |
| Auto-accept connections | `setAutoAcceptConnections(_:)` | `setAutoAcceptConnections(…)` | `false` |
| Auto-accept transfers | `setAutoAcceptTransfers(_:)` | `setIncomingTransferPolicy(…)` (+ deprecated `setAutoAcceptTransfers`) | manual |
| Mode / online config | `setMode(_:)`, `setOnlineConfig(_:)` | `setMode(…)`, `setOnlineConfig(…)` | `offlineOnly` / `OFFLINE_ONLY` |
| Telemetry endpoint | `setTelemetryEndpoint(url:appToken:)` | `setTelemetryEndpoint(url, appToken)` | none |
| iOS only: Wi-Fi fetch on a Bluetooth wake | `setBackgroundWifiUpgrade(_:)` | — | `true` |
| Android only | — | `setTrustStore`, `setTransferWatchdog`, `setContentProvider`, `setOnSyncEventListener`, `setOnWifiStateChangedListener`, `setAutoDisconnectAfterTransfer` | see KDoc |

There is no transport option. `setOfflineTransport` is a deprecated migration escape hatch, documented only in
the migration guide ([Android](../README.md#212-migrating-from-052)) (§ 9).

### 1.3 Discovery, connection, peers

| Concept | iOS | Android |
|---|---|---|
| Neighbor list (full snapshot) | `DeviceDiscoveryListener.onNeighborsChanged(_:)` via `setDeviceDiscoveryListener(_:)` | `DeviceDiscoveryListener.onNeighborsChanged(neighbors)` |
| Neighbor | `struct Neighbor { endpointId, displayName }` | `data class Neighbor(endpointId, displayName)` |
| Connect (optional before sending since 0.7.2: a send connects a discovered recipient by itself, § 3.1) | `inviteNeighbors(endpointIds:)`, `acceptInvitation(endpointId:)`, `rejectInvitation(endpointId:)` | `inviteNeighbors(…)`, `acceptInvitation(…)`, `rejectInvitation(…)` |
| Connection events | `ConnectionListener` (`onIncomingConnectionRequest`, `onConnectionStateChanged`), `setConnectionListener(_:tag:)` | same |
| Connected right now | `connectedPeers: [Neighbor]` (**new**) | `connectedPeers: List<Neighbor>` |
| Capabilities of a peer | `peerInfo(endpointId:) -> PeerInfo?` | `peerInfo(endpointId): PeerInfo?` |
| Capability changes | `PeerLinksListener.onPeerLinksChanged(_:)`, `setPeerLinksListener(_:tag:)` | `PeerLinksListener.onPeerLinksChanged(peer)`, `setPeerLinksListener(…)` |
| Android only | — | `disconnect(endpointId)`, `setNeighborArrivalListener`, `isTransferInProgress`, `activeTransfers`, `isWifiEnabled()` |

`PeerInfo` (same fields on both platforms):

| Field | Type (iOS / Android) | Meaning |
|---|---|---|
| `neighbor` | `Neighbor` | same `endpointId` as in `onNeighborsChanged` |
| `platform` | `PeerPlatform` `.ios/.android/.unknown` / `IOS/ANDROID/UNKNOWN` | announced by the peer over Bluetooth (Network.framework peers are iPhones) |
| `links` | `Set<PeerLink>` `.wifi/.bluetooth` / `WIFI/BLUETOOTH` | links established now |
| `wifiCapabilities` | `Set<String>` | Wi-Fi technologies the peer offers: `wifi:nw` (iPhone), `wifi:p2p` (Wi-Fi Direct), `wifi:aware` (Wi-Fi Aware) |
| `maxFileBytes` | `Int64?` / `Long?` | largest total size sendable **now**; `nil`/`null` = no limit (Wi-Fi channel open). Over Bluetooth = `min(local cap, peer cap)` |
| `canUpgradeToWifi` (**new**) | `Bool` / `Boolean` | `true`: a Wi-Fi channel is open or can be brought up with this peer, so a send above `maxFileBytes` **waits for Wi-Fi**. `false` (iPhone ↔ Android, Wi-Fi off, Android API < 29): a send above `maxFileBytes` is refused with `tooLargeForBluetooth` |
| `isForeground` | `Bool` / `Boolean` | peer app in the foreground |
| `alias` (**new**) | `String?` | human name announced by the peer when `neighbor.displayName` is a technical id (§ 8); `nil` otherwise. UI: `alias ?? neighbor.displayName` |

### 1.4 Sending

| Concept | iOS | Android |
|---|---|---|
| Send files, typed result (connects discovered recipients by itself since 0.7.2) | `trySendFiles(endpointIds:files:metadata:) -> SendFilesResult` | `trySendFiles(endpointIds, files, metadata, disconnectAfterTransfer?): SendFilesResult` |
| Send files, legacy (same rules) | `sendFiles(endpointIds:files:metadata:) -> String?` | `sendFiles(…): String?` (+ overload with `disconnectAfterTransfer`: in the default mode only `true` drops the link after the transfer; `Builder.setAutoDisconnectAfterTransfer` applies to the Nearby transport only) |
| Result | `enum SendFilesResult { case started(transferId:), refused(SendRefusalReason) }`, `var transferId: String?` | `sealed class SendFilesResult { Started(transferId), Refused(reason) }`, `val transferIdOrNull: String?` |
| Refusal reasons | `SendRefusalReason`: `notReady`, `sourceUnreadable`, `noConnectedRecipient` (since 0.7.2: no recipient connected **or known**), `tooLargeForBluetooth` | `NOT_READY`, `SOURCE_UNREADABLE`, `NO_CONNECTED_RECIPIENT` (same), `TOO_LARGE_FOR_BLUETOOTH` |
| Cancel (sender or receiver, any state) | `cancelTransfer(transferId:)` | `cancelTransfer(transferId)` |
| Small messages (≤ 24 000 bytes) | `sendBytes(endpointIds:bytes:) -> Bool` | `sendBytes(endpointIds, bytes): Boolean` |
| Receive small messages | `setOnAppBytesReceivedListener(_:tag:)`, `OnAppBytesReceivedListener` (= `AppBytesListener`) `.onAppBytesReceived(from:bytes:)` | `setOnAppBytesReceivedListener(…)`, `OnAppBytesReceivedListener.onAppBytesReceived(fromPeer, bytes)` |

### 1.5 Receiving and transfer events

| Concept | iOS | Android |
|---|---|---|
| Listener | `TransferListener` (`onTransferInvitation`, `onTransferStateChanged`, `onTransferEvent`), `setTransferListener(_:tag:)` | same |
| Accept / reject an invitation | `acceptTransfer(transferId:)`, `rejectTransfer(transferId:)` | same |
| Invitation | `TransferInvitation { transferId, sender, files, totalBytes, customMetadata }` | same fields |
| File descriptor | `TransferFileInfo { id, name, size, mimeType }` | same |
| States | `TransferState`: `idle, invited, accepted, inProgress, finished, cancelled, failed` | `TRANSFER_IDLE … TRANSFER_FAILED` |
| Events | `TransferEvent`: `transferProgress`, `fileProgress`, `fileCompleted`, `fileFailed`, `transferFailed` | same five + Android-only `BulkSendStarted`, `BulkSendFinished` |
| Receiver: "a large payload waits for you" | `PendingPayloadListener.onPendingPayload(_:)`, `PendingPayload` (`expiresAt: Date`) | `PendingPayloadListener.onPendingPayload(pending)`, `PendingPayload` (`expiresAtMs: Long`) |
| Sender: "your send waits for Wi-Fi" (**new**, default no-op) | `PendingPayloadListener.onOutgoingPendingPayload(transferId:recipient:expiresAt:upgrade:)` | `PendingPayloadListener.onOutgoingPendingPayload(transferId, recipient, expiresAtMs, upgrade)` |
| Online / reporting | `OnlineEventListener`, `TransferHandoffListener`, `reportDownloadedFile`, `reportRemovedFile`, `declareNeed`, `cancelNeed`, `handleFcmMessage`, `handleFcmToken` | same names |

### 1.6 Failure reasons (`TransferErrorReason`)

| iOS | Android | Emitted when |
|---|---|---|
| `peerDisconnected` | `PEER_DISCONNECTED` | the recipient / sender left during the transfer |
| `invitationRejected` | `INVITATION_REJECTED` | the receiver rejected (`rejectTransfer`, or refused the Bluetooth wake-up) |
| `sourceUnreadable` | `SOURCE_UNREADABLE` | the source file disappeared or became unreadable **after** the transfer started |
| `storageFailure` | `STORAGE_FAILURE` | the receiver could not write the file |
| `payloadFailure` | `PAYLOAD_FAILURE` | link or stream failure, or no progress for 10 s (progress watchdog) |
| `tooLargeForBluetooth` (**new**) | `TOO_LARGE_FOR_BLUETOOTH` (**new**) | too large for Bluetooth and no Wi-Fi possible, found out after the send (§ 3.2) |
| `cancelled` | `CANCELLED` | cancelled through the API |
| `connectionTimeout` | `CONNECTION_TIMEOUT` | the Wi-Fi channel awaited for a large send never came up before expiry (10 min); since 0.7.2 also: no link to a not-yet-connected recipient within 25 s (or connection refused), or the Wi-Fi channel could not be brought up again within 45 s after a late acceptance (Android) |
| — | `STALLED` | Android, deprecated Nearby escape hatch only (`setTransferWatchdog`) |
| `backendError`, `controlChannelError` | `BACKEND_ERROR`, `CONTROL_CHANNEL_ERROR` | online mode |
| `unknown` | `UNKNOWN` | unclassified |

The wire form used in exchange reports and handoffs is the Swift case name on both platforms
(`connectionTimeout`, `tooLargeForBluetooth`…).

## 2. Links (chosen by the SDK)

| Pair | Discovery, wake-up, `sendBytes`, files ≤ cap | Larger files |
|---|---|---|
| iPhone ↔ iPhone | Bluetooth LE (Wi-Fi when a channel is open) | Network.framework (AWDL, TLS-PSK): a Bluetooth wake-up reaches the peer, the file leaves when the Wi-Fi channel opens (foreground, or the ~25 s background wake window) |
| Android ↔ Android (API 29+) | Bluetooth LE (Wi-Fi when a channel is open) | Wi-Fi Direct (Wi-Fi Aware as fallback), negotiated over Bluetooth, no user dialog |
| iPhone ↔ Android | Bluetooth LE | **none**: refused up front (`tooLargeForBluetooth`) |

One neighbor per phone whatever the number of links. Both SDKs speak the same Bluetooth protocol (v1).
A 0.6.0 phone sees neither a 0.4.1 iPhone (MultipeerConnectivity) nor a 0.5.2 Android phone (Nearby): see the
migration guide ([Android](../README.md#212-migrating-from-052)).

## 3. Sending semantics

### 3.1 Route decided per recipient before anything is created

| Case (per recipient) | `sendBytes` | `trySendFiles` |
|---|---|---|
| Wi-Fi channel open | Wi-Fi | `started`, files over Wi-Fi |
| Bluetooth only, total ≤ `maxFileBytes` | Bluetooth | `started`, invitation and files over Bluetooth |
| Bluetooth only, total > `maxFileBytes`, `canUpgradeToWifi` | Bluetooth | `started`, **waits for Wi-Fi**: a Bluetooth wake-up reaches the peer (receiver: `onPendingPayload`), the sender gets `onOutgoingPendingPayload` (state stays `invited`), the invitation leaves over Wi-Fi when the channel opens (≤ 10 min; `connectionTimeout` / `CONNECTION_TIMEOUT` at expiry) |
| Bluetooth only, total > `maxFileBytes`, not `canUpgradeToWifi` (iPhone ↔ Android) | Bluetooth | **`refused(tooLargeForBluetooth)` / `Refused(TOO_LARGE_FOR_BLUETOOTH)`**: no transfer, no event. One such recipient refuses the whole send |
| Discovered (or connected earlier), not connected now (0.7.2) | `false` | `started`: the SDK invites the recipient itself (as `inviteNeighbors`); the transfer to it starts once the link is up, then the rows above apply. No link within **25 s**, or connection refused: that recipient gets `failed` + `transferFailed(connectionTimeout)` / `CONNECTION_TIMEOUT`. A mixed send (connected + to link) is one transfer that leaves once all are linked, or at 25 s for those that are |
| Unknown id (neither connected nor discovered), or sharing off | `false` | `refused(noConnectedRecipient)` — only when **none** of the ids is connected or known |

`total` is the sum of all files of the call. The app reads `peerInfo(endpointId).maxFileBytes` and
`canUpgradeToWifi` **before** sending to decide (e.g. recompress an image under the cap for an Android peer, or
accept to wait for Wi-Fi with an iPhone), and gets the same answer as a typed refusal.

### 3.2 "Too large for Bluetooth": every way the app is told

| When | Signal |
|---|---|
| Before sending | `peerInfo(endpointId).maxFileBytes` + `canUpgradeToWifi == false` |
| At the send, `trySendFiles` | `refused(tooLargeForBluetooth)` / `Refused(TOO_LARGE_FOR_BLUETOOTH)`: nothing created, no event |
| At the send, legacy `sendFiles` | returns a transfer id, then for **every** recipient `failed` + `transferFailed(tooLargeForBluetooth)` (nothing left the device), so apps that only listen to events learn the reason |
| After the send started | `failed` + `transferFailed(tooLargeForBluetooth)` when: the recipient answers that it cannot bring Wi-Fi up (e.g. its Wi-Fi is off); a recipient still linked over Bluetooth stops offering any shared Wi-Fi technology while the send waits; the Wi-Fi channel is lost after the invitation, the file would have to go over Bluetooth and Wi-Fi can no longer be used with that recipient; a recipient linked by the send itself (0.7.2) turns out, once linked, unable to take the file over Bluetooth or Wi-Fi |

**Pending invitation (Android 0.7.2).** The Wi-Fi channel opened for a transfer is kept while the invitation
awaits the recipient's decision (at most 5 min; released on accept, reject, cancel or failure), so a recipient can
take its time to accept. If the channel is gone anyway at acceptance, the sender brings Wi-Fi up again before
sending and fails only if that does not succeed within 45 s (`CONNECTION_TIMEOUT`). In 0.6.0 the channel was torn
down after 30 s idle and the sender failed with a misleading `TOO_LARGE_FOR_BLUETOOTH`.

Never a silent stall, never a generic `payloadFailure` for this cause. A recipient that **disconnects** while
the send waits for Wi-Fi keeps its chance until expiry (`connectionTimeout`).

### 3.3 `trySendFiles` outcomes

- `started(transferId)` / `Started(transferId)`: the outcome arrives through the `TransferListener`
  (`finished`, `transferFailed(reason)`, `cancelled`), per recipient. Since 0.7.2 `started` does **not** mean
  "the recipient is connected": the transfer may still wait for the link the SDK is opening (≤ 25 s, then
  `connectionTimeout` / `CONNECTION_TIMEOUT` for that recipient).
- `refused(reason)` / `Refused(reason)`: nothing was created, nothing left the device, **no event follows**.
- `sendFiles` returns `nil` / `null` on any refusal, except `tooLargeForBluetooth` (§ 3.2); since 0.7.2 it returns
  a transfer id for known, not-yet-connected recipients.

### 3.4 `cancelTransfer`

Valid for all recipients and all sender-side states: waiting for acceptance, waiting for Wi-Fi (the
Bluetooth wake-up is withdrawn), in flight (the Wi-Fi file stream is aborted; a small Bluetooth file already
queued may still leave, its completion is ignored). The SDK then reports `cancelled` / `TRANSFER_CANCELLED`
once per recipient and **nothing else** for that transfer, so the app may delete the source file right after.
Unknown or finished id: no-op.

### 3.5 Limits

| Limit | Value |
|---|---|
| Files over Bluetooth | 256 KiB per send by default (sum of files), configurable 0…2 MiB; effective = min of both sides. 256 KiB take 7–20 s on an established link |
| End-to-end padding | the cap applies to the bytes the SDK sends. An app that encrypts and pads (size buckets) must size the plaintext so that the **padded ciphertext** stays under the cap |
| `sendBytes` | ≤ 24 000 bytes per call |
| Wake-up metadata | `customMetadata` > 2 048 bytes is not carried by the Bluetooth wake-up (`PendingPayload.customMetadata == nil`); it still arrives with the invitation |
| Bluetooth links | 8 simultaneous |
| Waiting for Wi-Fi | 10 min |
| Progress watchdog | 10 s without progress → `payloadFailure` |

## 4. Large payloads waiting for Wi-Fi

**Receiver** — `onPendingPayload(PendingPayload)`, delivered **once per `transferId`**, also when iOS relaunched
the app in the background for Bluetooth: the moment to post a local notification. Fields: `transferId`, `sender`,
`totalBytes`, `fileCount`, `mimeType`, `customMetadata`, `preferredWifi` (`"nw"`, `"p2p"`, `"aware"`),
`expiresAt` / `expiresAtMs`, `upgrade` (`inProgress` / `deferredUntilForeground` / `unavailable`; Kotlin
`PendingPayload.Upgrade.IN_PROGRESS` / `DEFERRED_UNTIL_FOREGROUND` / `UNAVAILABLE`). The regular invitation
(same `transferId`) follows over Wi-Fi.

**Sender** — `onOutgoingPendingPayload(transferId, recipient, expiresAt, upgrade)`: once per recipient when the
send is parked waiting for Wi-Fi (`inProgress` until the recipient answers), again if the recipient answers that
it waits for its foreground (`deferredUntilForeground`). An iPhone receiver in the background gets a ~25 s window
on the Bluetooth wake during which Wi-Fi runs (`setBackgroundWifiUpgrade`, default on); otherwise the transfer
leaves when it returns to the foreground, within the 10 min.

## 5. Platform-specific APIs (no counterpart, by design)

- **iOS**: `setBackgroundWifiUpgrade` (Network.framework window on a Bluetooth wake), `HopcastIdentityError`.
- **Android**: `HopcastService` + `NotificationParameters` + `ServiceActions` (foreground service),
  `getMissingPermissions()`, `runProtocolSelfCheck()`, `sessionId` + `Tiebreaker`, `isWifiEnabled()`,
  `HopcastIdentityException`, and features of the deprecated Nearby escape hatch (auto-sync `ContentProvider` /
  `SyncEvent`, `TrustStore`, `setTransferWatchdog`, bulk sends, `setAutoDisconnectAfterTransfer`).

## 6. Differences on purpose

- **Result helpers**: `SendFilesResult.transferId` (Swift optional) vs `transferIdOrNull` (Kotlin idiom; a
  `transferId` property on the sealed base would clash with `Started.transferId`).
- **Dates**: `expiresAt: Date` vs `expiresAtMs: Long`.
- **Errors**: `HopcastIntegrationError` (Swift `Error`) vs `HopcastIntegrationException` (Kotlin exception),
  like `HopcastIdentityError` / `HopcastIdentityException`.

## 7. Integration requirements (checked by `build()`)

| iOS (`Info.plist`) | Android |
|---|---|
| `NSBluetoothAlwaysUsageDescription` (non-empty) → `.infoPlistKey` | device API level ≥ 26 → `MinApiLevel(26, actual)` |
| `UIBackgroundModes` contains `bluetooth-central` and `bluetooth-peripheral` → `.backgroundMode` | Bluetooth, Wi-Fi, location (API ≤ 32), `NEARBY_WIFI_DEVICES` (API 33+), foreground-service permissions in the merged manifest (declared by the SDK; missing only if removed) → `ManifestPermission(name)` |
| `NSLocalNetworkUsageDescription` (non-empty) → `.infoPlistKey` | a service with `android:foregroundServiceType="connectedDevice"` (e.g. `fr.hopcast.sdk.service.HopcastService`, or the app's own), checked on API 29+ → `ForegroundService(service, type)` |
| `NSBonjourServices` contains `_<serviceId>._tcp` → `.bonjourService` | runtime permissions not granted yet: **not** an integration error, see `getMissingPermissions()` |

Lifecycle rules:
- iOS: build the SDK and register listeners in `application(_:didFinishLaunchingWithOptions:)` on **every**
  launch (also background relaunches by CoreBluetooth state restoration), before returning.
- Android: build once per process at every launch (Application or service), request the runtime permissions
  before `startSharing()`, keep the process alive with the `connectedDevice` foreground service for background
  operation. API 26–28: Bluetooth only (no dialog-free Wi-Fi Direct below API 29): `canUpgradeToWifi` is
  `false` and large files are refused with `tooLargeForBluetooth`.
- `build()` twice returns the existing instance; configuration changes after the first `build()` are ignored
  (after an integration error, `build()` checks again).

## 8. Display name in online / hybrid modes

In `onlineOnly` / `hybrid`, a phone advertises its backend device id (`dev_…`) as `Neighbor.displayName`: the
cloud orchestrator matches peers on it. The name given to the Builder travels next to it and is read with
`peerInfo(endpointId).alias`. In `offlineOnly`, `displayName` is already that name and `alias` is `nil`. When a
peer's app is relaunched, the SDK retires the stale instance within ~3 s instead of showing a duplicate until
the liveness timeout.

## 9. Changes since the previous public releases

**Additions** (iOS since 0.4.1; Android since 0.5.2): automatic Bluetooth LE + Wi-Fi mode;
`setBluetoothMaxFileBytes`; `peerInfo`, `PeerInfo` (with `canUpgradeToWifi`, `alias`), `PeerPlatform`,
`PeerLink`, `PeerLinksListener`; `PendingPayloadListener` (with `onOutgoingPendingPayload`), `PendingPayload`;
`trySendFiles`, `SendFilesResult`, `SendRefusalReason`; `TransferErrorReason.tooLargeForBluetooth` /
`TOO_LARGE_FOR_BLUETOOTH`; `integrationError`, `buildOrThrow`, `HopcastIntegrationError` /
`HopcastIntegrationException`, `IntegrationRequirement`; `offlineTransport` (read-only); iOS: `sendBytes`,
`setOnAppBytesReceivedListener`, `OnAppBytesReceivedListener`, `setBackgroundWifiUpgrade`, `connectedPeers`,
`TransferErrorReason.connectionTimeout`; Android: `getMissingPermissions()`.

**Deprecated** (still compile, with a warning):
- `Builder.setOfflineTransport(…)`: the SDK chooses the links. Kept only as a migration escape hatch during a
  mixed-version rollout (iOS `.both` / `.multipeer` to reach 0.4.1 iPhones; Android `NEARBY` to reach 0.5.2
  phones), documented in the migration guides. These values give up Bluetooth and cross-platform discovery.
- iOS `setAppBytesListener(_:tag:)` / `removeAppBytesListener(tag:)` → `setOnAppBytesReceivedListener(_:tag:)` /
  `removeOnAppBytesReceivedListener(tag:)`.
- Android (unchanged since 0.5.2): `Builder.setAutoAcceptTransfers` → `setIncomingTransferPolicy`;
  `setTransferHandoffListener(listener)` → `setTransferHandoffListener(listener, tag)`.

**Breaking changes**: none in signatures. Source and behaviour notes:
- New enum cases: `TransferErrorReason.tooLargeForBluetooth` (both), `connectionTimeout` (iOS). Swift:
  `HopcastKit.xcframework` is built with library evolution, a `switch` over an SDK enum needs `@unknown default`
  (already the case with 0.4.1). Kotlin: an exhaustive `when` over `TransferErrorReason` used as an expression
  needs an `else ->` branch.
- Links: iOS 0.4.1 used MultipeerConnectivity, Android 0.5.2 used Nearby Connections. 0.6.0 uses the automatic
  Bluetooth + Wi-Fi mode and sees neither (escape hatches above).
- Integration requirements are enforced (§ 7) instead of a silent fallback.
- Legacy `sendFiles` too large for Bluetooth: transfer id + `failed` / `transferFailed(tooLargeForBluetooth)`.
- Sender-side terminal outcome per recipient: a recipient that rejects the invitation gets `failed` +
  `transferFailed(invitationRejected)` (0.4.1 / 0.5.2: `cancelled` without reason); a recipient that disconnects
  during a send always gets `failed` + `transferFailed(peerDisconnected)`. Other recipients of a
  multi-recipient send continue.

## 10. Watch Together (0.7.2)

Synchronized group playback of one media between nearby devices, interoperable between Android 0.7.2 and iOS
HopcastKit 0.7.x. Android: opt in with `HopcastSDK.Builder.setWatchTogetherEnabled(true)`; package
`fr.hopcast.sdk.watchtogether` (`WatchTogether.host` / `join` / `setInvitationListener` / `invitations` /
`currentSession` / `isAvailable`, `WatchTogetherSession`, `WatchTogetherSource.LocalFile` / `Http`,
`WatchTogetherMedia`, `WatchTogetherState`, `WatchTogetherEvent`, `WatchTogetherEndReason`, `WatchTogetherError`,
`PlayerClock`); optional artifact `fr.hopcast:sdk-hopcast-android-media3:0.7.2` (`Media3PlayerClock`). Quick
start: [README § 2.14](../README.md#214-watch-together). Full Android reference and integration guide:
[docs.hopcast.io](https://docs.hopcast.io/features/watch-together/). iOS:
[Hopcast/hopcast-sdk-ios](https://github.com/Hopcast/hopcast-sdk-ios).

## 11. Changes in 0.7.2

**Additions (Android)**: Watch Together (§ 10); kill switch — `HopcastSDK.setSdkDisabledListener(listener)`
(`SdkDisabledListener.onSdkDisabled(SdkDisabledReason)`, called once on the main thread), `HopcastSDK.isDisabled`,
`SdkDisabledReason.SDK_KEY_REVOKED`, `HopcastIdentityException.SdkDisabled`. When the SDK key is revoked
(`403 {"error":"sdk key revoked"}` on token refresh) the SDK shuts down for good, purges its credentials and every
API becomes a silent no-op; only a build shipping a new key brings it back through `provision`.

**Behaviour changes (both platforms, no signature change, no new enum value)**:
- `trySendFiles` / `sendFiles` connect a discovered, not-connected recipient by themselves (§ 3.1); no link within
  25 s, or connection refused: `transferFailed(connectionTimeout)` / `CONNECTION_TIMEOUT` for that recipient.
  `noConnectedRecipient` / `NO_CONNECTED_RECIPIENT` only when no id is connected or known. `inviteNeighbors` before
  sending is optional.
- Android: the Wi-Fi channel is kept while an invitation awaits the recipient's decision (§ 3.2).
- Android: `Builder.setAutoDisconnectAfterTransfer` applies to the Nearby transport only; in the default mode only
  a send with `disconnectAfterTransfer = true` drops the link (documentation fix, behaviour unchanged).
