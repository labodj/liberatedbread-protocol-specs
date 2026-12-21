# eufyMake / AnkerMake — cloud login + device key (DSK)

> **Status**: Spec Available (unverified) — active; device key is cloud-fetched after account login
> **Protocol**: WiFi (HTTPS account API + MQTT/LAN control)
> **Manufacturer**: Anker (eufyMake / AnkerMake)
> **Manufacturer Status**: Active

## Overview

eufyMake (UV printer **E1**) and AnkerMake (FDM **M5 / M5C**) printers are
**cloud-account gated**. To control one, a client logs into an Anker/eufy
"passport" account, secures the API session with an **ECDH-P256** key exchange,
lists the account's printers, and fetches each printer's **per-device secret
key (DSK)**. The DSK is the credential a client **stores** and then uses as the
symmetric key for the device's control channel (MQTT with AES/CBC payloads, and
a LAN/P2P transfer path).

This page documents **only the login + key-provisioning part** — enough to log
in, fetch a device's key and store it — not the full print-control protocol. It
is the same "one-time cloud login → fetch per-device key → store it" shape as
[Roborock](roborock-local.md); the value worth extracting is the DSK.

## The flow

1. **Account login** (`passport.ankermake.com` / `mulpass.ankermake.com`) — email
   + password, or an email verification code. Five failed attempts trigger a
   cooldown; a trusted device can skip the code.
2. **Key exchange** — `POST /v3/app/oauth/key_exchange` (desktop `/v3/pc/...`),
   NIST P-256 ECDH. The client sends `client_public_key`, gets `server_public_key`,
   derives the shared secret. `auth_token` / `gtoken` carry identity afterward.
   **HTTP 463** → re-run key exchange; **401** → re-login.
3. **List printers** — `POST /v3/app/query_fdm_list` (FDM = the printer family).
4. **Fetch the key** — `POST /v3/app/equipment/get_dsk_keys` → per-device **DSK**.
   Store it keyed by device id.

## Where the key lives after that

The DSK is the symmetric key for the device's control channel: **MQTT** payloads
are **AES/CBC** encrypted, and there is a **LAN / Device-AP** transfer path
(admitting associated accounts only, including shared accounts). Device **sharing**
and an **unbind** call are the account-level access/revocation surface.

## Clean-room / confidence note

Everything here is **`reported`** — recovered by *static* inspection of the
shipped eufyMake Android app and the Anker Make Studio macOS slicer. No request
was made against the live API and no printer was driven. Byte-level details (DSK
length/encoding, the key-exchange signed value, AES/CBC IV handling) are open
questions. A specific MQTT client-id value and an internal broker hostname seen
in the build, and embedded app keys, were deliberately **not** recorded.

See `device-specs/devices/eufymake-ankermake-cloud-login.yaml` for the full
machine-readable spec and `research-notes/eufymake-ankermake-cloud-login.md` for
the derivation and open questions.

## References

- <https://www.eufymake.com>
- <https://support.eufymake.com>
