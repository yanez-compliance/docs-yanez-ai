# Backend API

This page documents the partner-facing API surface. Examples use sandbox
placeholder hosts and credentials.

| Environment | Base URL |
| --- | --- |
| Test | `https://ptest.yanez.ai` |
| Production | `https://yid.yanez.ai` |

## Validate a Record

`POST`{ .method .post } `/api/partners/records/validate`

Confirms whether a Yanez identity record exists and, optionally, that a public
key is bound to it. This is the only registry endpoint — there is no separate
registration step. Yanez manages the yid-key binding; partners use this
endpoint to verify it.

Run this after verifying the user's callback signature, before persisting the
binding. Returns booleans, not the record.

This endpoint requires [signed partner request authentication](../authentication.md).

### Request

```json
{
  "yid": "796aaf67d496447fa4059dcea80b03aa",
  "public_key": "0x3b6a0f..."
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `yid` | yes | Opaque 32-char hex record ID, case-insensitive. Validate only that it is 32 hex characters — do not assert UUID structure. |
| `public_key` | no | The user's public key for this `yid`. Raw hex, `0x` prefix optional, case-insensitive. Ed25519 = 64 hex chars; BLS12-381 G1 = 96 hex chars. Omit to check `yid` only. |

Unknown fields are rejected with `422`.

### Response — 200 OK

```json
{
  "yid_valid": true,
  "public_key_valid": true
}
```

The pair is confirmed only when **both** are `true`. If Yanez has turned on the
[strong device check](#strong-device-check) for your account, the response has a
third field, which you must also check.

| `yid` exists | `public_key` sent | Key bound | `yid_valid` | `public_key_valid` |
| :---: | :---: | :---: | :---: | :---: |
| yes | no | — | `true` | `null` |
| no | no | — | `false` | `null` |
| yes | yes | yes | `true` | `true` |
| yes | yes | no | `true` | `false` |
| no | yes | — | `false` | `false` |

An unknown `yid` returns `200` with `yid_valid: false` — **not a 404**. Branch
on the booleans, not the HTTP status. The endpoint only tells you whether the
key you supplied is bound — it never enumerates the keys on a record. A `yid`
may carry several keys; this endpoint only tests membership. Duplicate
detection happens at enrollment.

### Strong Device Check

The strong device check is available in test and production, for selected
partner accounts.

Google Play Integrity is Google's service for checking that an Android phone is
genuine and hasn't been tampered with. `MEETS_STRONG_INTEGRITY` is its strictest
result. If you need Android phones to pass at that level,
[ask Yanez](../../support.md#get-in-touch) to turn on the strong device check
for your account. It doesn't apply to iPhone or web users. Your responses then
include `registration_strong_integrity`:

```json
{
  "yid_valid": true,
  "public_key_valid": true,
  "registration_strong_integrity": true
}
```

| `registration_strong_integrity` | Meaning | What to do |
| :---: | --- | --- |
| `true` | The Android phone that registered this key had the strong result at its latest registration. | Continue. |
| `false` | The Android phone didn't have the strong result, or Yanez has no result for this key. | Refuse the signature or enrollment. |
| `null` | The check doesn't apply. The key was registered on an iPhone or the web, you didn't send `public_key`, or the key isn't valid for this `yid`. | Decide on `yid_valid` and `public_key_valid`. |
| Field missing | The check isn't turned on for your account in this environment. | If you rely on the check, refuse and contact Yanez. Otherwise, decide on `yid_valid` and `public_key_valid`. |

- Send the key that made the signature: the `group_public_key` in the callback's
  `keys` entry for `matched_tier`. Without a key, the field is always `null`.
- The result comes from the phone's latest registration, not from the signature
  you are checking.
- A key registered before Yanez started storing this result returns `false` until
  the same key is registered again from a phone that passes. Registering a
  different key, such as on a second phone, doesn't change it.
- In production, Yanez also refuses an Android registration that starts from your
  link if the phone doesn't pass. This rule doesn't cover a phone that registers
  without your link, so check the field on every signed callback.
- YanezYID signs on the phone and sends the result directly to you, so Yanez
  can't block the signature. The check protects you only if you refuse when the
  field is `false` or missing.

### Errors

| Status | When |
| --- | --- |
| `400` | `yid` not 32 hex chars; `public_key` non-hex or outside 32–256 bytes. |
| `401` | Signature or auth failed — generic, never says which check failed. |
| `422` | Missing `yid`, unknown field, or invalid JSON body. |
| `429` | More than 60 requests per 60 seconds per IP. Enforced before auth, so it can precede a `401`. Body: `{"detail":"Too many requests"}`. |

### Python Example

```python
import base64, hashlib, json, secrets
from datetime import datetime, timezone
from typing import Optional

import requests
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

BASE_URL   = "https://ptest.yanez.ai"
PARTNER_ID = "ptr_..."
KEY_ID     = "key-1"
PRIVATE_KEY = "..."  # 32-byte Ed25519 private key as hex
STRONG_DEVICE_CHECK = False  # True if Yanez turned on the check for your account


def b64url(raw: bytes) -> str:
    return base64.urlsafe_b64encode(raw).rstrip(b"=").decode()


def validate_pair(yid: str, public_key: Optional[str] = None) -> dict:
    path = "/api/partners/records/validate"
    payload = {"yid": yid}
    if public_key is not None:
        payload["public_key"] = public_key
    body = json.dumps(payload).encode()

    timestamp = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    nonce = secrets.token_urlsafe(18)
    body_hash = b64url(hashlib.sha256(body).digest())

    canonical = "\n".join([
        "YANEZ-SIG-V1", "POST", path, PARTNER_ID, KEY_ID, "EdDSA",
        timestamp, nonce, body_hash,
    ]).encode()
    sig = b64url(Ed25519PrivateKey.from_private_bytes(bytes.fromhex(PRIVATE_KEY)).sign(canonical))

    headers = {
        "Content-Type":           "application/json",
        "X-Yanez-Partner-Id":     PARTNER_ID,
        "X-Yanez-Key-Id":         KEY_ID,
        "X-Yanez-Signature-Alg":  "EdDSA",
        "X-Yanez-Timestamp":      timestamp,
        "X-Yanez-Nonce":          nonce,
        "X-Yanez-Content-SHA256": body_hash,
        "X-Yanez-Signature":      sig,
    }
    resp = requests.post(BASE_URL + path, data=body, headers=headers, timeout=10)
    resp.raise_for_status()
    return resp.json()


if __name__ == "__main__":
    result = validate_pair(yid="<yid>", public_key="0x<hex>")
    confirmed = result["yid_valid"] and result["public_key_valid"]
    # Treat a missing field like false, so a setup mistake can't skip the check.
    if STRONG_DEVICE_CHECK and result.get("registration_strong_integrity", False) is False:
        confirmed = False
    print("Confirmed" if confirmed else f"Rejected: {result}")
```

## Send a Signing Request by Push

`POST`{ .method .post } `/api/partners/signing-requests`

Sends a signing request to the user's phone as a push notification, so the user
doesn't have to scan a QR code. You send the same signed link you would show as
a QR code, plus the user's `yid`. Yanez stores the link for five minutes and
notifies every phone registered for that `yid`. The first phone to open the
notification gets the request; another phone that opens it sees an expired
message. After that, the flow is the same as a scanned QR code, and the result
arrives at your `callback`.

This endpoint requires [signed partner request authentication](../authentication.md).
The authenticated partner must be the partner whose `app_id` is in the link.

### Request

```json
{
  "payload": "https://yid.yanez.ai/open?message=...&callback=...&method=post&request_id=...&event=transaction.signed&description=...&terms=...&app_id=ptr_...&kid=key-1&app_sig=...",
  "yid": "796aaf67d496447fa4059dcea80b03aa"
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `payload` | yes | The complete signed link, up to 4,096 characters. See [Deep-Link Signing](../deep-link-signing.md). |
| `yid` | yes | The user's 32-character hex `yid`. |

### Response — 201 Created

```json
{
  "request_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "expires_at": "2026-10-06T18:05:00Z"
}
```

`201` means Yanez stored the request. It doesn't mean a phone received the
notification. If the user never responds, the request expires at `expires_at`.

### Errors

| Status | When |
| --- | --- |
| `400` | The link's `terms` is invalid. `detail` names the problem, for example `terms.title must be a non-blank string`. Also returned for `terms requires method=post` and `terms must appear at most once`. |
| `400` | The link is malformed or has no valid `request_id`. |
| `401` | Request authentication or the link's `app_sig` failed. |
| `403` | The link was signed by a different partner than the one calling. |
| `404` | Unknown `yid`. |
| `409` | This `request_id` was already used. |
