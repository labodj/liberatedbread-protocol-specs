# eufyMake / AnkerMake — cloud account login and device-key (DSK) provisioning

Clean-room research note. Derived facts only, from **static** inspection of two
publicly distributed vendor builds:

- the Android app **eufyMake** (`com.oceanwing.FDMPrint`, release `v4.3.0_9407`),
  a Flutter app whose Dart AOT image (`libapp.so`) and resources carry the
  endpoint, crypto and model strings cited below;
- the macOS desktop slicer **Anker Make Studio / "eufyStudio"**
  (`com.anker.pceufyMake`, `5.2.1`), a CEF/C++ app whose `libAnkerNet.dylib`
  carries the matching endpoint set and the `dsk_key` / `UpdateDeviceDsk`
  symbols.

No device, account, live network session or firmware was used by this project.
Nothing was decompiled to source and no vendor class/method names are recorded;
roles are paraphrased. This covers **local discovery, the account-login +
device-key provisioning, and the transport shape** — enough for a client to find
a printer on the LAN, log in, fetch its key and P2P id, store them, and know how
control is carried — but **not** the full print-control command set.

## The shape in one paragraph

The printers are **cloud-account gated**. A client logs into an Anker/eufy
"passport" account, runs an **ECDH P-256** handshake with the regional API to
get an encrypted session, lists the owner's printers, and calls a
**`get_dsk_keys`** endpoint that returns a **per-device secret key ("DSK")**.
The DSK is the credential the client **stores** and from then on uses as the
symmetric key for the device's control channel (MQTT with **AES/CBC** payloads,
and a LAN/P2P path). This is the same "one-time cloud login → fetch per-device
key → store it → control" pattern already captured in `roborock-local` — the
value worth extracting is the DSK.

## Hosts (by region / environment)

Production:

- `passport.ankermake.com`, `mulpass.ankermake.com` — account / "passport"
  identity (sign-in, profile, password reset, trusted-device verification).
- `make-app.ankermake.com` (US), `make-app-eu.ankermake.com` (EU) — the main
  app API that carries `key_exchange`, `query_fdm_list`, `get_dsk_keys`.
- `aiot-api-eu.ankermake.com` — AIoT API surface.
- `make-extend.ankermake.com`, `make-operation-web.ankermake.com`,
  `makeitreal.eufymake.com` — content / "Make It Real" AI / operations web.

Non-production (recorded only to mark them as NOT production, so a reader does
not treat them as control endpoints): `*-qa`/`*-ci`/`*-beta*` hosts under
`eufylife.com`, `mkitreal.com`, `eufymake.com`.

The desktop build ships pinned leaf certs named `make-us.crt`, `make-us-qa.crt`,
`make-cn.crt` and a `websocket_server.crt` + `websocket_server.key` — the latter
is the cert for the **local** WebSocket server the slicer runs for LAN/P2P
transfer, not a server credential of ours.

## Endpoints that matter for login + key storage

Paths appear under a version prefix (`/v1/…` legacy, `/v3/…` current) and a
caller segment (`/app/…` mobile, `/pc/…` desktop, `/slicer/…`).

| Purpose | Path (current) | Notes |
|---|---|---|
| Session key exchange | `/v3/app/oauth/key_exchange`, `/v3/pc/oauth/key_exchange`, `/openapi/oauth/key/exchange` | ECDH P-256; see below. |
| Account login (passport) | hosted on `passport`/`mulpass`; app also has an `app/muses/passport/login_alpc` web-login handler | email + password, or email verification **code**; trusted-device skip; lockout after 5 failed / "try again in 24 hours". |
| Profile / logout / reset | `/v3/passport/profile`, `/v3/passport/logout`, `/v3/passport/forget_password` | |
| User params | `/v3/pc/passport/get_user_params`, `…/update_user_params` | |
| **Device list** | `/v3/app/query_fdm_list` | enumerates the account's printers ("FDM" = the printer family). Also `query_maker_part`, `query_makerpart_list`, `get_accessories_list`. |
| **Device key fetch** | `/v3/app/equipment/get_dsk_keys` (also `/v1/app/equipment/get_dsk_keys`) | returns per-device **DSK**. Desktop net lib has a `dsk_key:` field and an `UpdateDeviceDsk(vector<string>)` store routine. |
| App version / OTA | `/v3/app/ota/get_app_version` | |
| Upload tokens | `/v3/pc/file/get_upload_token_batch`, `/v3/hub/cloud/get_uptoken_general` | for cloud file/project upload. |

An embedded app-identity path of the form
`/v3/get_auth_token/<app-uuid>/<app-id>/<channel>/<...>/` also exists; the
literal app UUID / app-id / channel values are app-wide constants baked into the
binary and are **placeholdered here** rather than copied, per the clean-room
rule on vendor-app internals.

## The ECDH session handshake

- Curve: **NIST P-256** (`prime256v1` / `secp256r1`). The mobile app uses
  pointycastle's `ecdh.dart` + `ecdh_kdf.dart`; the WebSocket crypto path logs
  an "ECDH Key Agreement Config" and a `refreshKey` that forces a new agreement.
- Fields seen: `client_public_key`, `server_public_key`, `public_key`,
  `algo_ecdh`, `gtoken`, `auth_token`, and a "key_exchange_tbs" (to-be-signed)
  construction. The derived shared secret keys the session; `auth_token` /
  `gtoken` carry identity on subsequent calls.
- Failure/retry tell: *"key exchange failed after 3 retries (HTTP 463), user
  need to relogin"* and *"response with HTTP 401, user need to relogin"* — i.e.
  **HTTP 463** is the app's "re-run key exchange / re-login" signal, 401 the
  token-expiry one.

## The DSK and the control channel

- The DSK is **per device**, fetched from `get_dsk_keys` after login, and
  **stored** by the client (the desktop keeps an offline-login cache file it
  can re-load; the Dart side persists an `alpcModel` blob).
- Control runs over **MQTT** (the desktop links an EMQX client; payloads are
  **AES/CBC** — the tell is a decrypt-error log "Mqtt Aes Cbc Decrypt Error!
  inlen:"). The MQTT **client-id format** is `dev_fdm_<40-hex>_…` (the hex looks
  like a SHA-1; the specific value and the broker's internal cluster hostname
  seen in the build are **not** recorded — one is a per-client id, the other an
  internal/CI name, neither a reusable product fact).
- **Device sharing** exists (invitation to share a device; shared accounts can
  connect in LAN/AP mode) and an `UnbindAccessoryDevice` call — so DSK access is
  tied to account association, and unbinding/sharing is the revocation surface.

## Discovery and local reachability (discover locally, auth via cloud)

The printer is **locally reachable** — the cloud is used to *authenticate and
identify*, not to carry the command path once set up.

- **Enumeration / identity is cloud.** `query_fdm_list` is the only way to learn
  a printer's identity and its **P2P id**; `get_dsk_keys` returns the DSK. You
  cannot list or key a printer purely locally.
- **Reachability is local, over ThroughTek P2P.** The stack is the older
  ThroughTek **PPPP / CS2** family (`PPPP_*`, `cs2p2p_*`, `ProbeDID`, `RlyPort`
  relay port, `APILicense`, `InitString`, `did:`). The SDK exposes a LAN-search
  entry point — `Enter %s(TargetID=%s, bEnableLanSearch=%d, UDP_Port=%d,
  ServerString=%s)` — and a `SearchDeviceApi`; it broadcasts a connect-by-id
  probe (UDP, to `255.255.255.255`) and a printer on the same segment answers,
  bringing the session up in LAN mode rather than over relay.
- The **LAN-search port was not recovered** from the artifacts (the format
  string takes `UDP_Port` as a parameter). `32108` is the CS2/PPPP stack
  default and is used in the spec as a hypothesis, not a confirmed fact.
- The `APILicense` and `InitString` (the ThroughTek SDK credential and the
  encoded server list) seen in the builds are **not** recorded — a licensed-SDK
  credential and vendor-app internals.
- A **LAN mode** and a **Device AP mode** exist ("LAN Mode", "Disable Device AP
  Mode"): when enabled, only associated accounts (incl. shared accounts) may
  connect. File/thumbnail/preview transfer has a LAN-direct path
  (`PrintThumbnailSendByLan`, `RegisterTransferDirect`, `WebSocketTransferData`,
  `TakePhotoLanData`); the desktop runs a local **WebSocket** server (TLS, the
  `websocket_server.*` pair) for it.

## Models the app/backend cover

The backend is shared across the vendor's printer line. Model tokens seen:
**eufyMake E1** (UV printer; internal `T5216` dominates the UV-printer strings,
with sibling `T52xx`/`T53xx`/`T33xx`/`T43xx` codes), and the **AnkerMake** FDM
3D printers **M5**, **M5C** (plus older `AnkerMake` references). The login + DSK
flow is common to them; model-specific print commands are out of scope here.

## Confidence

Everything above is **`reported`** (recovered by static inspection of the
shipped apps), not **`confirmed`** — no request was made against the live API
and no device was driven. Byte-level MQTT/DSK specifics (exact AES mode params,
IV handling, DSK length/encoding, the key-exchange TBS/signature layout) are
**open questions**: the symbols and error strings establish the mechanism, not
the full wire format.

## Open questions

- DSK exact length / encoding, and whether it is the raw AES key or a seed for a
  KDF; IV derivation for the MQTT AES/CBC payloads.
- The `key_exchange` request/response JSON field names and the TBS/signature
  construction (what is signed, with which key).
- Whether the LAN/Device-AP path authenticates with the same DSK or a separate
  LAN credential, and whether it survives the cloud going away.
- Whether `get_dsk_keys` returns one key or a set (the store routine takes a
  **vector** of strings), and how rotation/unbind invalidates a stored DSK.
