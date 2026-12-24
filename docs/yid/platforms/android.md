# Android App Integration

Android integrations use YanezYID on Android or an SDK flow for user
capture and platform attestation, while partner secrets stay on the partner
backend.

## Responsibilities

| Component | Responsibility |
| --- | --- |
| Partner Android app | Starts the user flow and displays status. |
| YanezYID (Android) | Performs biometric capture and YanezYID-side operations. |
| Partner backend | Signs partner API requests and validates resulting `yid` values. |
| Yanez backend | Verifies partner signatures, attestation, and record state. |

## Device Requirements

To register, an Android phone must pass Google Play Integrity, Google's check
that the phone is genuine, at the `MEETS_DEVICE_INTEGRITY` level or higher.
Emulators and most rooted phones don't pass.

In production, a phone must pass at the stricter `MEETS_STRONG_INTEGRITY` level
in two cases:

- **Your account has the strong device check, and the user registers from your
  link.** Yanez turns this check on for selected partners. See
  [Strong Device Check](../api/backend-api.md#strong-device-check).
- **The phone connects from a data center.** This applies to users of every
  partner. It means that Yanez identifies the phone's IP address as part of a
  hosting network, not a home or mobile one. A VPN can cause this. The rule also
  applies when a registered phone signs in to Yanez, so features that need Yanez,
  such as Pulse approvals, can fail until the user changes networks.

If a phone doesn't pass, Yanez refuses the registration, and YanezYID shows a
general error that doesn't name the cause. If a user can't register, ask them to
turn off any VPN and try again on a home or mobile network. This helps only when
the network is the cause. If your account has the strong device check, the user
needs a phone that passes.

## Public Key Discovery

When the Android app needs to verify a partner-signed payload, it can fetch the
partner's active public keys:

```http
GET /api/partners/{partner_id}/public-keys
```

## App Handoff

YanezYID on Android opens via a signed deep link — the same signed link
contract as iOS. Deliver it as an **HTTPS App Link**:
`{DEEP_LINK_BASE}?...` (e.g. `https://yid.yanez.ai/open?...`). The link is
verified against `/.well-known/assetlinks.json` on that domain and falls back
to the Play Store automatically when the app isn't installed or hasn't claimed
the link yet, so it is safe to render as a QR code.

The **custom scheme** `yanezbio://sign?...` (a `BROWSABLE` intent filter on
the `yanezbio` scheme, with no Digital Asset Links verification) is
**deprecated**. It still works but fails silently if the app isn't installed —
migrate to the HTTPS form. See
[Custom Scheme (Deprecated)](../deep-link-signing.md#custom-scheme-deprecated).

A partner delivers the link as a QR code or tappable link and the OS routes it
to the installed YanezYID app.

See [Deep Link Signing](../deep-link-signing.md) for the full parameter
reference, the `DEEP_LINK_BASE` per environment, signing steps, and a Python
example.

The partner private key remains on the backend. The Android app receives only
public or short-lived flow data.

## Completion

After the Android flow completes, the partner backend should validate any
returned `yid` using:

```http
POST /api/partners/records/validate
```

If the [strong device check](../api/backend-api.md#strong-device-check) is on for
your account, send the key that made the signature as `public_key`: the
`group_public_key` in the callback's `keys` entry for `matched_tier`. Require
`yid_valid` and `public_key_valid` to be `true`, and refuse when
`registration_strong_integrity` is `false` or missing.
