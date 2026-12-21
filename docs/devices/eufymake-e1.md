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

## Why identify-only

Discovery, the login/key provisioning and the transport shape are documented,
but the full print-control command set (the integer `commandType` vocabulary and
MQTT payload formats) is not yet reproduced, and the ThroughTek probe/reply byte
formats and the confirmed LAN-search port are open questions. The P2P port
`32108` in the spec is the CS2/PPPP stack default, a hypothesis — not a value
recovered from the artifacts.

## Clean-room / confidence note

Everything here is **`reported`** — recovered by *static* inspection of the
shipped eufyMake Android app and the Anker Make Studio macOS slicer. No request
was made against the live API, no device was discovered on a LAN and no printer
was driven. A specific MQTT client-id value, an internal broker hostname, the
ThroughTek APILicense/InitString and embedded app keys seen in the builds were
deliberately **not** recorded.

See `device-specs/devices/eufymake-e1.yaml` for the full machine-readable spec
and `research-notes/eufymake-e1-cloud-login.md` for the derivation and open
questions.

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
