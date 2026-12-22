# eufyMake E1 / AnkerMake M5 / M5C

> **Status**: Identify-only (untested) — active; LAN-controllable, cloud-authenticated
> **Protocol**: WiFi (cloud enumeration + MQTT over a ThroughTek P2P LAN tunnel)
> **Manufacturer**: Anker (eufyMake / AnkerMake)
> **Manufacturer Status**: Active

## Overview

The eufyMake **E1** (UV printer) and AnkerMake **M5 / M5C** (FDM 3D printers)
are **locally controllable but cloud-authenticated**. The printer is reachable
on the LAN, but a client needs two things it can only get from the vendor cloud:
the printer's **per-device key (DSK)** and its **P2P identifier**. Both are
handed out once, after an account login; from then on control runs locally.

In short — **discover locally, authenticate via the cloud**:

- **Enumeration / identity**: cloud. `POST /v3/app/query_fdm_list` after login is
  the only way to learn a printer's identity and P2P id.
- **Reachability**: local. The ThroughTek **PPPP** (`cs2p2p`) P2P SDK broadcasts
  a UDP LAN search; a printer on the same segment answers and the session comes
  up in LAN mode (relay/P2P off-LAN). A reply names the printer only by its P2P
  id, so the cloud list is still needed to name and key it.
- **Control**: local, over the P2P tunnel — **MQTT with AES/CBC payloads**,
  encrypted under the DSK. A cloud MQTT (EMQX) path carries the same format
  off-LAN; a LAN-direct TLS WebSocket handles file/thumbnail/preview transfer.

## The login + key flow (the part to store)

1. **Account login** (`passport.ankermake.com` / `mulpass.ankermake.com`) — email
   + password, or an email verification code. Five failed attempts → cooldown;
   a trusted device can skip the code.
2. **Key exchange** — `POST /v3/app/oauth/key_exchange` (desktop `/v3/pc/...`),
   NIST P-256 ECDH. `auth_token` / `gtoken` carry identity afterward.
   **HTTP 463** → re-run key exchange; **401** → re-login.
3. **List printers** — `POST /v3/app/query_fdm_list` (FDM = the printer family);
   each entry carries the **P2P id**.
4. **Fetch the key** — `POST /v3/app/equipment/get_dsk_keys` → per-device **DSK**.
   Store the DSK **and** the P2P id keyed by device id.

Once the DSK + P2P id are cached, the cloud is out of the command path; what
stays cloud-dependent is first-time bootstrap, off-LAN control, map/project/AI
("Make It Real") features and firmware.

## The local control plane (observed)

A large slice of the local command surface the static work left open has since
been **observed live** on an owner's own E1 (model `V8260`, firmware `4.0.x`)
driven from Anker Make Studio, reading the app's already-decrypted plaintext.
Derived facts only — no serials, keys, tokens, user id, LAN addresses or design
content are recorded. Highlights:

- **Framing**: commands are JSON on a P2P command channel (`XZYH` magic, id,
  type, length, body) opened by a `handshake`; bulk transfer runs on a separate
  file channel in 1 MiB blocks. Crypto is per-session **ECDH P-256 + AES-CBC**.
  Status pushes mirror over **both** P2P and cloud MQTT.
- **Status model**: a `1000` push with `{state, step}` — `0` idle, `2` printing,
  `4` test print, `5` maintenance, `7` moving, `8` pre-print check, `10` error.
- **Print job**: for the flatbed photo path the job is a **tar of a camera
  alignment JPEG + an 8-bit RGBA PNG (~720 dpi)** — the **printer does the RIP
  itself**; the slicer sends RGBA, not pre-separated CMYK+White+Gloss. Print
  params (`printModel`, `craft_mode`, `printQuality`, `white_offset` in mm) ride
  the `1068` history record.
- **Maintenance / motion** (the gap now filled): regular clean `1102` (per-channel
  `area` mask C,M,Y,K,W,G), ~9-min `1116`, enhanced `1201`, 45-min deep clean
  `1207`, white-ink recovery `1188`, jog `1142`, built-in test print `1064`.
- **Faults**: `1085` error pushes — cartridge-slot-removed `0xFD011000{05..0A}`,
  print-complete `0xFD01030012`.

Full write-up and clean-room scope: `research-notes/eufymake-e1-p2p-control.md`.

## Why still identify-only

The command surface is documented but not yet driven end-to-end by an
independent local client, and the **cloud-free bootstrap is unproven** (the
capture host was logged in). The ThroughTek probe/reply byte formats and the
confirmed LAN-search port remain open; the P2P port `32108` in the spec is the
CS2/PPPP stack default, a hypothesis — not a value recovered from the artifacts.
Whether a pre-separated raster (PRN) path exists over P2P for texture/2.5D is
also open — every observed job uploaded an RGBA image.

## Clean-room / confidence note

Two bases, kept distinct:

- The **discovery, cloud-login and DSK/transport-shape** facts are **`reported`**
  — recovered by *static* inspection of the shipped eufyMake Android app and the
  Anker Make Studio macOS slicer. No request was made against the live API, no
  device was discovered on a LAN, and the cloud-free bootstrap was not driven.
- The **local control-plane** facts (command vocabulary, framing, status model,
  print-job container, maintenance) are **observed live** on an owner's own unit,
  read from the app's already-decrypted plaintext.

Either way, derived facts only: a specific MQTT client-id value, an internal
broker hostname, the ThroughTek APILicense/InitString and embedded app keys from
the builds, and the owner's serials, keys, tokens, user id, LAN addresses and
printed design were all deliberately **not** recorded.

See `device-specs/devices/eufymake-e1.yaml` for the full machine-readable spec,
`research-notes/eufymake-e1-cloud-login.md` for the cloud-login derivation, and
`research-notes/eufymake-e1-p2p-control.md` for the observed control plane.

## Related specs

Same "cloud-authenticated, locally-controlled" family, worth reading side by
side:

- [Roborock (local)](roborock-local.md) — one-time cloud login for a per-device
  local key, then local TCP.
- [iRobot Roomba](irobot-roomba.md) — local MQTT keyed by a per-robot secret;
  there the key can also be pulled off the robot locally with no account
  (`pairing.pin.source: derived`), where eufyMake's DSK is cloud-only
  (`vendor_app`).
- `furbo-dog-camera` — the same ThroughTek PPPP P2P stack (cloud device list +
  UDP LAN search).

## References

- <https://www.eufymake.com>
- <https://support.eufymake.com>
